<script setup lang="ts">
import { computed, ref, shallowRef, watch } from 'vue'
import { api } from '@/api'
import { useConsole } from '@/console'
import { useI18n } from '@/i18n'
import { usableAccount } from '@/quota'
import type { Account, Model, UsagePair, UsageReport } from '@/types'
import { useUsageFormat } from './format'

type AccountTier = 'free' | 'pro' | 'ultra'

interface TierLimit {
  maxRequests: number
  maxTokens: number
}

interface ModelQuotaRule {
  free: TierLimit | null
  pro: TierLimit | null
  ultra: TierLimit | null
  unavailableNote?: string
}

interface ResolvedQuota {
  available: boolean
  maxRequests: number
  maxTokens: number
  unavailableReason: string
}

interface AccountModelUsage {
  accountId: string
  label: string
  tier: AccountTier
  requests: number
  tokens: number
  reqPct: number
}

// Free / Pro / Ultra 三档单号限额配置；未列出的目录模型会自动同步显示实时次数与 Token
const KNOWN_QUOTAS = new Map<string, ModelQuotaRule>([
  [
    'gemini-4-carbon',
    {
      free: null,
      pro: null,
      ultra: { maxRequests: 150, maxTokens: 20_000_000 },
      unavailableNote: '不可用 (仅限 Ultra)',
    },
  ],
  [
    'gemini-4-neon',
    {
      free: null,
      pro: { maxRequests: 50, maxTokens: 15_000_000 },
      ultra: { maxRequests: 150, maxTokens: 20_000_000 },
      unavailableNote: '不可用 (免费号不可用)',
    },
  ],
  [
    'gemini-4-argon',
    {
      free: null,
      pro: { maxRequests: 50, maxTokens: 15_000_000 },
      ultra: { maxRequests: 150, maxTokens: 20_000_000 },
      unavailableNote: '不可用 (免费号不可用)',
    },
  ],
  [
    'gemini-4-hydrogen',
    {
      free: { maxRequests: 50, maxTokens: 10_000_000 },
      pro: { maxRequests: 100, maxTokens: 25_000_000 },
      ultra: { maxRequests: 150, maxTokens: 35_000_000 },
    },
  ],
  [
    'gemini-3.1-pro-preview',
    {
      free: null,
      pro: { maxRequests: 50, maxTokens: 13_000_000 },
      ultra: { maxRequests: 100, maxTokens: 16_000_000 },
      unavailableNote: '不可用 (免费号不可用)',
    },
  ],
  [
    'gemini-3.8-flash',
    {
      free: { maxRequests: 50, maxTokens: 5_000_000 },
      pro: { maxRequests: 100, maxTokens: 25_000_000 },
      ultra: { maxRequests: 150, maxTokens: 30_000_000 },
    },
  ],
  [
    'gemini-3.6-flash',
    {
      free: { maxRequests: 50, maxTokens: 5_000_000 },
      pro: { maxRequests: 100, maxTokens: 25_000_000 },
      ultra: { maxRequests: 150, maxTokens: 30_000_000 },
    },
  ],
  [
    'gemini-3-flash-preview',
    {
      free: { maxRequests: 50, maxTokens: 5_000_000 },
      pro: { maxRequests: 100, maxTokens: 11_000_000 },
      ultra: { maxRequests: 150, maxTokens: 15_000_000 },
    },
  ],
  [
    'gemini-3.5-flash-lite',
    {
      free: { maxRequests: 100, maxTokens: 11_000_000 },
      pro: { maxRequests: 100, maxTokens: 25_000_000 },
      ultra: { maxRequests: 150, maxTokens: 30_000_000 },
    },
  ],
  [
    'gemini-3.1-flash-lite',
    {
      free: { maxRequests: 100, maxTokens: 5_000_000 },
      pro: { maxRequests: 100, maxTokens: 11_000_000 },
      ultra: { maxRequests: 150, maxTokens: 15_000_000 },
    },
  ],
])

// 兼容 pg- / build- / assistant- 等渠道前缀，自动归并到对应主模型
function normalizeModelId(raw: string, knownSet: Set<string>): string {
  if (knownSet.has(raw)) return raw
  const stripped = raw.replace(/^(?:pg|build|assistant)-/, '')
  if (knownSet.has(stripped)) return stripped
  return raw
}

// 仅按账户权益等级识别 Free / Pro / Ultra
function accountTier(acc: Account): AccountTier {
  const tier = acc.benefit_tier.toLowerCase()
  if (tier.includes('ultra')) return 'ultra'
  if (tier.includes('pro')) return 'pro'
  return 'free'
}

function tierDisplayLabel(tier: AccountTier): string {
  if (tier === 'ultra') return 'Ultra'
  if (tier === 'pro') return 'Pro'
  return 'Free'
}

function tierBadgeClass(tier: AccountTier): string {
  if (tier === 'ultra') return 'bg-purple-500/20 text-purple-300'
  if (tier === 'pro') return 'bg-sky-500/20 text-sky-300'
  return 'bg-gray-500/20 text-gray-400'
}

function resolveSingleTierQuota(rule: ModelQuotaRule, tier: AccountTier): ResolvedQuota {
  const limit = rule[tier]
  if (!limit) {
    return {
      available: false,
      maxRequests: 0,
      maxTokens: 0,
      unavailableReason: rule.unavailableNote ?? '当前等级不可用',
    }
  }
  return {
    available: true,
    maxRequests: limit.maxRequests,
    maxTokens: limit.maxTokens,
    unavailableReason: '',
  }
}

function resolvePoolQuota(
  rule: ModelQuotaRule,
  poolAccounts: Account[],
  scaleByPool: boolean,
): ResolvedQuota {
  if (poolAccounts.length === 0) {
    return resolveSingleTierQuota(rule, 'pro')
  }

  if (scaleByPool) {
    let maxRequests = 0
    let maxTokens = 0
    let eligible = 0
    for (const acc of poolAccounts) {
      const limit = rule[accountTier(acc)]
      if (!limit) continue
      eligible++
      maxRequests += limit.maxRequests
      maxTokens += limit.maxTokens
    }
    if (eligible === 0) {
      return {
        available: false,
        maxRequests: 0,
        maxTokens: 0,
        unavailableReason: rule.unavailableNote ?? '当前号池无可用账号',
      }
    }
    return {
      available: true,
      maxRequests,
      maxTokens,
      unavailableReason: '',
    }
  }

  // 单号基准：优先按号池内存在的 Pro -> Ultra -> Free 顺序取单号额度
  const presentTiers = new Set(poolAccounts.map(accountTier))
  const fallbackOrder: AccountTier[] = ['pro', 'ultra', 'free']
  for (const tier of fallbackOrder) {
    if (presentTiers.has(tier) && rule[tier]) {
      return resolveSingleTierQuota(rule, tier)
    }
  }
  return {
    available: false,
    maxRequests: 0,
    maxTokens: 0,
    unavailableReason: rule.unavailableNote ?? '当前号池无可用账号',
  }
}

const props = defineProps<{
  report: UsageReport
  accounts: Account[]
  models: Model[]
  baseQuery: () => URLSearchParams | null
  quotaDay: boolean
}>()

const emit = defineEmits<{
  filter: [model: string]
  quotaDay: []
}>()

const { config } = useConsole()
const { errorText } = useI18n()
const { compact, integer } = useUsageFormat()

const filterMode = ref<'all' | 'quota' | 'used'>('all')
const scaleByPool = ref(true)
const selectedAccount = ref<string>('all')
const pairs = shallowRef<UsagePair[]>([])
const pairsError = ref('')

async function loadPairs(): Promise<void> {
  const query = props.baseQuery()
  if (query === null) return
  try {
    pairs.value = await api.usagePairs(query)
    pairsError.value = ''
  } catch (reason) {
    pairsError.value = errorText(reason)
  }
}

watch(
  () => props.report,
  () => void loadPairs(),
  { immediate: true },
)

watch(
  () => props.accounts,
  (list) => {
    if (selectedAccount.value === 'all') return
    if (!list.some((acc) => acc.id === selectedAccount.value)) {
      selectedAccount.value = 'all'
    }
  },
)

const hiddenModelSet = computed(() => {
  const raw = config.value?.hide_models ?? ''
  return new Set(
    raw
      .split(',')
      .map((item) => item.trim())
      .filter((item) => item !== ''),
  )
})

// 与「实时模型目录」同步：排除不可用及手动关闭 API 开关的模型
const activeCatalogModels = computed(() =>
  props.models.filter(
    (model) => model.unavailable === undefined && !hiddenModelSet.value.has(model.id),
  ),
)

const knownModelSet = computed(() => {
  const set = new Set<string>(KNOWN_QUOTAS.keys())
  for (const model of props.models) {
    set.add(model.id)
  }
  return set
})

const accountMap = computed(() => {
  const map = new Map<string, Account>()
  for (const acc of props.accounts) {
    map.set(acc.id, acc)
  }
  return map
})

const usableAccounts = computed(() => props.accounts.filter(usableAccount))
const poolSourceAccounts = computed(() =>
  usableAccounts.value.length > 0 ? usableAccounts.value : props.accounts,
)
const usableAccountsCount = computed(() => usableAccounts.value.length)

const accountLabelMap = computed(() => {
  const map = new Map<string, string>()
  for (const acc of props.accounts) {
    map.set(acc.id, acc.label || acc.id)
  }
  return map
})

// 统计每个账号在当前时间窗口内的总请求数
const accountTotals = computed(() => {
  const map = new Map<string, { requests: number; tokens: number }>()
  for (const pair of pairs.value) {
    const prev = map.get(pair.account) ?? { requests: 0, tokens: 0 }
    map.set(pair.account, {
      requests: prev.requests + pair.requests,
      tokens: prev.tokens + pair.total_tokens,
    })
  }
  return map
})

// 顶部账号切换列表：可用账号优先，其次按请求次数降序
const accountTabs = computed(() => {
  const seen = new Set<string>()
  const list: {
    id: string
    label: string
    usable: boolean
    tier: AccountTier
    requests: number
  }[] = []
  for (const acc of props.accounts) {
    seen.add(acc.id)
    const totals = accountTotals.value.get(acc.id)
    list.push({
      id: acc.id,
      label: acc.label || acc.id,
      usable: usableAccount(acc),
      tier: accountTier(acc),
      requests: totals?.requests ?? 0,
    })
  }
  for (const [accountId, totals] of accountTotals.value.entries()) {
    if (seen.has(accountId)) continue
    list.push({
      id: accountId,
      label: accountId,
      usable: false,
      tier: 'free',
      requests: totals.requests,
    })
  }
  return list.sort(
    (a, b) =>
      Number(b.usable) - Number(a.usable) ||
      b.requests - a.requests ||
      a.label.localeCompare(b.label),
  )
})

const totalAllRequests = computed(() => {
  if (pairs.value.length > 0) {
    return pairs.value.reduce((sum, pair) => sum + pair.requests, 0)
  }
  return props.report.totals.requests
})

// 按归并后的模型聚合各账号使用明细
const modelUsageMap = computed(() => {
  const map = new Map<
    string,
    {
      totalRequests: number
      totalTokens: number
      byAccount: Map<string, { requests: number; tokens: number }>
    }
  >()
  const known = knownModelSet.value

  if (pairs.value.length > 0) {
    for (const pair of pairs.value) {
      const modelId = normalizeModelId(pair.model, known)
      let entry = map.get(modelId)
      if (!entry) {
        entry = { totalRequests: 0, totalTokens: 0, byAccount: new Map() }
        map.set(modelId, entry)
      }
      entry.totalRequests += pair.requests
      entry.totalTokens += pair.total_tokens
      const prevAcc = entry.byAccount.get(pair.account) ?? { requests: 0, tokens: 0 }
      entry.byAccount.set(pair.account, {
        requests: prevAcc.requests + pair.requests,
        tokens: prevAcc.tokens + pair.total_tokens,
      })
    }
    return map
  }

  for (const group of props.report.groups.model ?? []) {
    const modelId = normalizeModelId(group.key, known)
    let entry = map.get(modelId)
    if (!entry) {
      entry = { totalRequests: 0, totalTokens: 0, byAccount: new Map() }
      map.set(modelId, entry)
    }
    entry.totalRequests += group.requests
    entry.totalTokens += group.total_tokens
  }
  return map
})

// 组合实时目录模型 + 当天有使用记录但不在当前启用目录中的模型
const displayModels = computed(() => {
  const list: string[] = []
  const seen = new Set<string>()

  for (const model of activeCatalogModels.value) {
    seen.add(model.id)
    list.push(model.id)
  }

  if (list.length === 0) {
    for (const modelId of KNOWN_QUOTAS.keys()) {
      seen.add(modelId)
      list.push(modelId)
    }
  }

  for (const [modelId, usage] of modelUsageMap.value.entries()) {
    if (seen.has(modelId) || usage.totalRequests <= 0) continue
    seen.add(modelId)
    list.push(modelId)
  }

  return list
})

const items = computed(() => {
  const selectedAcc =
    selectedAccount.value === 'all' ? undefined : accountMap.value.get(selectedAccount.value)
  const selectedTier: AccountTier = selectedAcc ? accountTier(selectedAcc) : 'free'

  return displayModels.value.map((modelId) => {
    const rule = KNOWN_QUOTAS.get(modelId)
    const hasQuota = rule !== undefined
    const entry = modelUsageMap.value.get(modelId)
    let usedRequests = 0
    let usedTokens = 0

    if (entry) {
      if (selectedAccount.value === 'all') {
        usedRequests = entry.totalRequests
        usedTokens = entry.totalTokens
      } else {
        const accUsage = entry.byAccount.get(selectedAccount.value)
        usedRequests = accUsage?.requests ?? 0
        usedTokens = accUsage?.tokens ?? 0
      }
    }

    const resolved: ResolvedQuota = !rule
      ? { available: true, maxRequests: 0, maxTokens: 0, unavailableReason: '' }
      : selectedAccount.value === 'all'
        ? resolvePoolQuota(rule, poolSourceAccounts.value, scaleByPool.value)
        : resolveSingleTierQuota(rule, selectedTier)

    const reqPct =
      resolved.available && resolved.maxRequests > 0
        ? Math.min(100, (usedRequests / resolved.maxRequests) * 100)
        : 0
    const tokPct =
      resolved.available && resolved.maxTokens > 0
        ? Math.min(100, (usedTokens / resolved.maxTokens) * 100)
        : 0
    const maxPct = Math.max(reqPct, tokPct)

    const accountBreakdown: AccountModelUsage[] = []
    if (entry && selectedAccount.value === 'all') {
      for (const [accountId, stats] of entry.byAccount.entries()) {
        if (stats.requests <= 0 && stats.tokens <= 0) continue
        const acc = accountMap.value.get(accountId)
        const accTier: AccountTier = acc ? accountTier(acc) : 'free'
        const accLimit = rule ? (rule[accTier]?.maxRequests ?? 0) : 0
        accountBreakdown.push({
          accountId,
          label: accountLabelMap.value.get(accountId) ?? accountId,
          tier: accTier,
          requests: stats.requests,
          tokens: stats.tokens,
          reqPct: accLimit > 0 ? Math.min(100, (stats.requests / accLimit) * 100) : 0,
        })
      }
      accountBreakdown.sort((a, b) => b.requests - a.requests || b.tokens - a.tokens)
    }

    return {
      model: modelId,
      hasQuota,
      available: resolved.available,
      unavailableReason: resolved.unavailableReason,
      usedRequests,
      usedTokens,
      maxRequests: resolved.maxRequests,
      maxTokens: resolved.maxTokens,
      reqPct,
      tokPct,
      maxPct,
      accountBreakdown,
    }
  })
})

const visibleItems = computed(() => {
  if (filterMode.value === 'used') return items.value.filter((item) => item.usedRequests > 0)
  if (filterMode.value === 'quota') return items.value.filter((item) => item.hasQuota)
  return items.value
})

const usedCount = computed(() => items.value.filter((item) => item.usedRequests > 0).length)
const quotaCount = computed(() => items.value.filter((item) => item.hasQuota).length)
const availableCount = computed(() => items.value.filter((item) => item.available).length)

const selectedAccountLabel = computed(() => {
  if (selectedAccount.value === 'all') return ''
  return accountLabelMap.value.get(selectedAccount.value) ?? selectedAccount.value
})

const selectedAccountTier = computed<AccountTier | null>(() => {
  if (selectedAccount.value === 'all') return null
  const acc = accountMap.value.get(selectedAccount.value)
  return acc ? accountTier(acc) : 'free'
})

function filterBtnClass(active: boolean): string {
  return active ? 'bg-raised text-white' : 'text-gray-400 hover:text-gray-200'
}

function accountTabClass(active: boolean): string {
  if (active) {
    return 'border-blue-500/50 bg-blue-500/15 font-medium text-blue-200'
  }
  return 'border-line bg-canvas text-gray-400 hover:bg-raised/60 hover:text-gray-200'
}

function accountBadgeClass(requests: number): string {
  return requests > 0 ? 'bg-green-500/15 text-green-300' : 'bg-raised/80 text-gray-500'
}

function hasAccountBreakdown(item: (typeof items.value)[number]): boolean {
  return selectedAccount.value === 'all' && item.accountBreakdown.length > 0
}

function barColor(pct: number): string {
  if (pct >= 90) return 'bg-red-500'
  if (pct >= 70) return 'bg-yellow-400'
  return 'bg-green-500'
}

function formatPct(pct: number): string {
  if (pct === 0) return '0%'
  if (pct < 0.1) return '<0.1%'
  return `${pct >= 10 ? pct.toFixed(0) : pct.toFixed(1)}%`
}

function statusInfo(item: (typeof items.value)[number]): { text: string; tone: string } {
  if (!item.available) {
    return { text: item.unavailableReason || '不可用', tone: 'bg-red-500/15 text-red-400' }
  }
  if (item.hasQuota && item.maxPct >= 100) {
    return { text: '已用尽', tone: 'bg-red-500/15 text-red-400' }
  }
  if (item.hasQuota && item.maxPct >= 80) {
    return { text: '接近上限', tone: 'bg-yellow-500/15 text-yellow-400' }
  }
  if (item.usedRequests > 0) {
    return { text: '使用中', tone: 'bg-green-500/15 text-green-400' }
  }
  return { text: '未使用', tone: 'bg-gray-500/15 text-gray-400' }
}
</script>

<template>
  <section class="min-w-0 rounded-lg border border-line bg-panel" aria-label="模型配额与用量">
    <header class="flex flex-wrap items-center gap-x-3 gap-y-2 border-b border-line px-4 py-3">
      <div class="mr-auto flex flex-wrap items-center gap-x-2.5 gap-y-0.5">
        <h3 class="text-sm font-semibold text-gray-200">模型配额与用量</h3>
        <span
          v-if="selectedAccount !== 'all'"
          class="inline-flex items-center gap-1.5 text-xs font-medium text-blue-400"
        >
          当前账号：{{ selectedAccountLabel }}
          <span
            v-if="selectedAccountTier"
            class="rounded px-1.5 py-0.5 text-[10px] font-medium"
            :class="tierBadgeClass(selectedAccountTier)"
          >
            {{ tierDisplayLabel(selectedAccountTier) }}
          </span>
        </span>
        <span class="text-xs text-gray-500">
          已用 {{ usedCount }} / {{ availableCount }} 个可用模型
        </span>
        <button
          v-if="!quotaDay"
          type="button"
          class="text-xs text-blue-400 hover:text-blue-300"
          @click="emit('quotaDay')"
        >
          当前非配额日，点击切换
        </button>
      </div>

      <div class="flex flex-wrap items-center gap-2">
        <div
          v-if="selectedAccount === 'all' && usableAccountsCount > 1"
          class="inline-flex rounded-md border border-line bg-canvas p-0.5"
          role="radiogroup"
          aria-label="配额计算口径"
        >
          <button
            type="button"
            role="radio"
            :aria-checked="!scaleByPool"
            class="rounded px-2 py-0.5 text-xs transition-colors"
            :class="filterBtnClass(!scaleByPool)"
            @click="scaleByPool = false"
          >
            单号基准
          </button>
          <button
            type="button"
            role="radio"
            :aria-checked="scaleByPool"
            class="rounded px-2 py-0.5 text-xs transition-colors"
            :class="filterBtnClass(scaleByPool)"
            @click="scaleByPool = true"
          >
            号池总额 ({{ usableAccountsCount }}号)
          </button>
        </div>

        <div
          class="inline-flex rounded-md border border-line bg-canvas p-0.5"
          role="radiogroup"
          aria-label="模型显示筛选"
        >
          <button
            type="button"
            role="radio"
            :aria-checked="filterMode === 'all'"
            class="rounded px-2.5 py-0.5 text-xs transition-colors"
            :class="filterBtnClass(filterMode === 'all')"
            @click="filterMode = 'all'"
          >
            全部目录 ({{ items.length }})
          </button>
          <button
            type="button"
            role="radio"
            :aria-checked="filterMode === 'quota'"
            class="rounded px-2.5 py-0.5 text-xs transition-colors"
            :class="filterBtnClass(filterMode === 'quota')"
            @click="filterMode = 'quota'"
          >
            已设限额 ({{ quotaCount }})
          </button>
          <button
            type="button"
            role="radio"
            :aria-checked="filterMode === 'used'"
            class="rounded px-2.5 py-0.5 text-xs transition-colors"
            :class="filterBtnClass(filterMode === 'used')"
            @click="filterMode = 'used'"
          >
            仅看已用 ({{ usedCount }})
          </button>
        </div>
      </div>
    </header>

    <div
      v-if="accountTabs.length > 0"
      class="flex flex-wrap items-center gap-1.5 border-b border-line bg-canvas/30 px-4 py-2.5"
      role="tablist"
      aria-label="按账号查看模型用量"
    >
      <span class="mr-1 text-xs text-gray-500">账号视角：</span>
      <button
        type="button"
        role="tab"
        :aria-selected="selectedAccount === 'all'"
        class="inline-flex items-center gap-1.5 rounded-md border px-2.5 py-1 text-xs transition-colors"
        :class="accountTabClass(selectedAccount === 'all')"
        @click="selectedAccount = 'all'"
      >
        <span>全部账号</span>
        <span class="rounded bg-raised/80 px-1.5 py-0.5 text-[11px] text-gray-300 tabular-nums">
          {{ integer(totalAllRequests) }}次
        </span>
      </button>

      <button
        v-for="acc in accountTabs"
        :key="acc.id"
        type="button"
        role="tab"
        :aria-selected="selectedAccount === acc.id"
        class="inline-flex max-w-64 items-center gap-1.5 rounded-md border px-2.5 py-1 text-xs transition-colors"
        :class="accountTabClass(selectedAccount === acc.id)"
        @click="selectedAccount = acc.id"
      >
        <span
          class="size-1.5 shrink-0 rounded-full"
          :class="acc.usable ? 'bg-green-500' : 'bg-gray-500'"
        ></span>
        <span v-tooltip.overflow="acc.label" class="min-w-0 truncate">{{ acc.label }}</span>
        <span
          class="shrink-0 rounded px-1 py-0.5 text-[10px] font-medium"
          :class="tierBadgeClass(acc.tier)"
        >
          {{ tierDisplayLabel(acc.tier) }}
        </span>
        <span
          class="shrink-0 rounded px-1.5 py-0.5 text-[11px] tabular-nums"
          :class="accountBadgeClass(acc.requests)"
        >
          {{ integer(acc.requests) }}次
        </span>
      </button>
    </div>

    <div
      v-if="pairsError"
      class="border-b border-line bg-red-500/10 px-4 py-2 text-xs text-red-300"
      role="alert"
    >
      分账号用量读取失败：{{ pairsError }}
    </div>

    <div v-if="visibleItems.length === 0" class="px-4 py-8 text-center text-xs text-gray-500">
      {{
        selectedAccount === 'all'
          ? '当前时间范围内暂无符合条件的模型记录'
          : `账号「${selectedAccountLabel}」在当前时间范围内暂无使用记录`
      }}
    </div>

    <div
      v-else
      class="grid max-h-[36rem] grid-cols-1 gap-3 overflow-y-auto p-4 [scrollbar-gutter:stable] @min-[36rem]:grid-cols-2 @min-[58rem]:grid-cols-3 @min-[84rem]:grid-cols-5"
    >
      <div
        v-for="item in visibleItems"
        :key="item.model"
        class="flex flex-col rounded-lg border border-line bg-canvas/50 p-3 transition-colors"
        :class="item.available ? 'cursor-pointer hover:bg-raised/40' : 'opacity-65'"
        @click="item.available && emit('filter', item.model)"
      >
        <div class="mb-2.5 flex items-center justify-between gap-2">
          <span
            v-tooltip.overflow="item.model"
            class="min-w-0 truncate text-xs font-semibold text-gray-200"
          >
            {{ item.model }}
          </span>
          <span
            class="shrink-0 rounded-full px-2 py-0.5 text-[11px] font-medium"
            :class="statusInfo(item).tone"
          >
            {{ statusInfo(item).text }}
          </span>
        </div>

        <template v-if="item.available && item.hasQuota">
          <div class="space-y-2.5">
            <div>
              <div class="mb-1 flex items-baseline justify-between gap-2 text-xs tabular-nums">
                <span class="text-gray-500">次数</span>
                <span>
                  <span class="font-semibold text-gray-200">{{ integer(item.usedRequests) }}</span>
                  <span class="text-gray-500"> / {{ integer(item.maxRequests) }} 次</span>
                  <span class="ml-1 text-[11px] text-gray-500">({{ formatPct(item.reqPct) }})</span>
                </span>
              </div>
              <div class="h-1.5 w-full overflow-hidden rounded-full bg-raised">
                <div
                  class="h-full rounded-full transition-all duration-300"
                  :class="barColor(item.reqPct)"
                  :style="{ width: `${item.reqPct}%` }"
                ></div>
              </div>
            </div>

            <div>
              <div class="mb-1 flex items-baseline justify-between gap-2 text-xs tabular-nums">
                <span class="text-gray-500">Token</span>
                <span>
                  <span class="font-semibold text-gray-200">{{ compact(item.usedTokens) }}</span>
                  <span class="text-gray-500"> / {{ compact(item.maxTokens) }}</span>
                  <span class="ml-1 text-[11px] text-gray-500">({{ formatPct(item.tokPct) }})</span>
                </span>
              </div>
              <div class="h-1.5 w-full overflow-hidden rounded-full bg-raised">
                <div
                  class="h-full rounded-full transition-all duration-300"
                  :class="barColor(item.tokPct)"
                  :style="{ width: `${item.tokPct}%` }"
                ></div>
              </div>
            </div>
          </div>
        </template>

        <template v-else-if="item.available">
          <div class="space-y-2">
            <div class="flex items-baseline justify-between gap-2 text-xs tabular-nums">
              <span class="text-gray-500">次数</span>
              <span class="font-semibold text-gray-200">{{ integer(item.usedRequests) }} 次</span>
            </div>
            <div class="flex items-baseline justify-between gap-2 text-xs tabular-nums">
              <span class="text-gray-500">Token</span>
              <span class="font-semibold text-gray-200">{{ compact(item.usedTokens) }}</span>
            </div>
          </div>
        </template>

        <div v-else class="py-3 text-xs text-gray-500">
          <template v-if="item.usedRequests > 0">
            已记录 {{ integer(item.usedRequests) }} 次 · {{ compact(item.usedTokens) }}
          </template>
          <template v-else>当前账户等级无可用配额</template>
        </div>

        <div v-if="hasAccountBreakdown(item)" class="mt-3 border-t border-line/70 pt-2.5">
          <div class="mb-1.5 text-[11px] text-gray-500">分账号使用明细</div>
          <ul class="space-y-1.5">
            <li
              v-for="acc in item.accountBreakdown"
              :key="acc.accountId"
              class="rounded px-1.5 py-1 text-[11px] transition-colors hover:bg-raised/70"
              @click.stop="selectedAccount = acc.accountId"
            >
              <div class="flex items-center justify-between gap-2 tabular-nums">
                <span v-tooltip.overflow="acc.label" class="min-w-0 truncate text-gray-300">
                  {{ acc.label }}
                </span>
                <span class="shrink-0 text-gray-400">
                  <strong class="font-medium text-gray-200">{{ integer(acc.requests) }}</strong>
                  次 · {{ compact(acc.tokens) }}
                </span>
              </div>
              <div
                v-if="item.hasQuota && acc.reqPct > 0"
                class="mt-1 h-1 w-full overflow-hidden rounded-full bg-raised"
              >
                <div
                  class="h-full rounded-full"
                  :class="barColor(acc.reqPct)"
                  :style="{ width: `${acc.reqPct}%` }"
                ></div>
              </div>
            </li>
          </ul>
        </div>
      </div>
    </div>
  </section>
</template>
