<script setup lang="ts">
import { computed, ref, shallowRef, watch } from 'vue'
import { api } from '@/api'
import { useI18n } from '@/i18n'
import { usableAccount } from '@/quota'
import type { Account, UsagePair, UsageReport } from '@/types'
import { useUsageFormat } from './format'

interface ModelQuotaRule {
  model: string
  maxRequests: number
  maxTokens: number
  ultraOnly?: boolean
  ultraMaxRequests?: number
  ultraMaxTokens?: number
}

interface AccountModelUsage {
  accountId: string
  label: string
  requests: number
  tokens: number
  reqPct: number
}

const MODEL_QUOTAS: ModelQuotaRule[] = [
  { model: 'gemini-4-argon', maxRequests: 50, maxTokens: 15_000_000 },
  { model: 'gemini-4-neon', maxRequests: 50, maxTokens: 15_000_000 },
  { model: 'gemini-4-hydrogen', maxRequests: 100, maxTokens: 25_000_000 },
  { model: 'gemini-3.1-pro-preview', maxRequests: 50, maxTokens: 13_000_000 },
  { model: 'gemini-3.8-flash', maxRequests: 100, maxTokens: 25_000_000 },
  { model: 'gemini-3.6-flash', maxRequests: 100, maxTokens: 25_000_000 },
  { model: 'gemini-3-flash-preview', maxRequests: 100, maxTokens: 11_000_000 },
  { model: 'gemini-3.5-flash-lite', maxRequests: 100, maxTokens: 25_000_000 },
  { model: 'gemini-3.1-flash-lite', maxRequests: 100, maxTokens: 11_000_000 },
  {
    model: 'gemini-4-carbon',
    maxRequests: 0,
    maxTokens: 0,
    ultraOnly: true,
    ultraMaxRequests: 150,
    ultraMaxTokens: 20_000_000,
  },
]

const QUOTA_MODEL_SET = new Set(MODEL_QUOTAS.map((item) => item.model))

// 兼容 pg- / build- / assistant- 等渠道前缀，自动归并到对应主模型配额
function normalizeModelId(raw: string): string {
  if (QUOTA_MODEL_SET.has(raw)) return raw
  const stripped = raw.replace(/^(?:pg|build|assistant)-/, '')
  if (QUOTA_MODEL_SET.has(stripped)) return stripped
  return raw
}

// 判断账号是否为 Ultra（通过权益等级或可用模型列表识别）
function isUltraAccount(acc: Account): boolean {
  return (
    acc.benefit_tier.toLowerCase().includes('ultra') ||
    acc.callable_models.includes('gemini-4-carbon') ||
    acc.models.includes('gemini-4-carbon')
  )
}

const props = defineProps<{
  report: UsageReport
  accounts: Account[]
  baseQuery: () => URLSearchParams | null
  quotaDay: boolean
}>()

const emit = defineEmits<{
  filter: [model: string]
  quotaDay: []
}>()

const { errorText } = useI18n()
const { compact, integer } = useUsageFormat()

const filterMode = ref<'all' | 'used'>('all')
const scaleByPool = ref(false)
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

const accountMap = computed(() => {
  const map = new Map<string, Account>()
  for (const acc of props.accounts) {
    map.set(acc.id, acc)
  }
  return map
})

const usableAccounts = computed(() => props.accounts.filter(usableAccount))
const usableAccountsCount = computed(() => Math.max(1, usableAccounts.value.length))
const usableUltraCount = computed(() => usableAccounts.value.filter(isUltraAccount).length)

const multiplier = computed(() => {
  return selectedAccount.value === 'all' && scaleByPool.value ? usableAccountsCount.value : 1
})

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
  const list: { id: string; label: string; usable: boolean; ultra: boolean; requests: number }[] =
    []
  for (const acc of props.accounts) {
    seen.add(acc.id)
    const totals = accountTotals.value.get(acc.id)
    list.push({
      id: acc.id,
      label: acc.label || acc.id,
      usable: usableAccount(acc),
      ultra: isUltraAccount(acc),
      requests: totals?.requests ?? 0,
    })
  }
  for (const [accountId, totals] of accountTotals.value.entries()) {
    if (seen.has(accountId)) continue
    list.push({
      id: accountId,
      label: accountId,
      usable: false,
      ultra: false,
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

  if (pairs.value.length > 0) {
    for (const pair of pairs.value) {
      const modelId = normalizeModelId(pair.model)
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
    const modelId = normalizeModelId(group.key)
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

const items = computed(() => {
  const selectedAcc =
    selectedAccount.value === 'all' ? undefined : accountMap.value.get(selectedAccount.value)
  const selectedIsUltra = selectedAcc ? isUltraAccount(selectedAcc) : false

  return MODEL_QUOTAS.map((rule) => {
    const entry = modelUsageMap.value.get(rule.model)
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

    let available = true
    let maxRequests: number
    let maxTokens: number

    if (rule.ultraOnly) {
      if (selectedAccount.value === 'all') {
        available = usableUltraCount.value > 0 || usedRequests > 0
        const ultraMultiplier = scaleByPool.value ? Math.max(1, usableUltraCount.value) : 1
        maxRequests = available ? (rule.ultraMaxRequests ?? 150) * ultraMultiplier : 0
        maxTokens = available ? (rule.ultraMaxTokens ?? 20_000_000) * ultraMultiplier : 0
      } else {
        available = selectedIsUltra || usedRequests > 0
        maxRequests = available ? (rule.ultraMaxRequests ?? 150) : 0
        maxTokens = available ? (rule.ultraMaxTokens ?? 20_000_000) : 0
      }
    } else {
      const baseReq =
        selectedIsUltra && rule.ultraMaxRequests !== undefined
          ? rule.ultraMaxRequests
          : rule.maxRequests
      const baseTok =
        selectedIsUltra && rule.ultraMaxTokens !== undefined ? rule.ultraMaxTokens : rule.maxTokens
      maxRequests = baseReq * multiplier.value
      maxTokens = baseTok * multiplier.value
    }

    const reqPct =
      available && maxRequests > 0 ? Math.min(100, (usedRequests / maxRequests) * 100) : 0
    const tokPct = available && maxTokens > 0 ? Math.min(100, (usedTokens / maxTokens) * 100) : 0
    const maxPct = Math.max(reqPct, tokPct)

    const accountBreakdown: AccountModelUsage[] = []
    if (entry && selectedAccount.value === 'all') {
      const singleAccLimit = rule.ultraOnly ? (rule.ultraMaxRequests ?? 150) : rule.maxRequests
      for (const [accountId, stats] of entry.byAccount.entries()) {
        if (stats.requests <= 0 && stats.tokens <= 0) continue
        accountBreakdown.push({
          accountId,
          label: accountLabelMap.value.get(accountId) ?? accountId,
          requests: stats.requests,
          tokens: stats.tokens,
          reqPct:
            available && singleAccLimit > 0
              ? Math.min(100, (stats.requests / singleAccLimit) * 100)
              : 0,
        })
      }
      accountBreakdown.sort((a, b) => b.requests - a.requests || b.tokens - a.tokens)
    }

    return {
      ...rule,
      available,
      usedRequests,
      usedTokens,
      maxRequests,
      maxTokens,
      reqPct,
      tokPct,
      maxPct,
      accountBreakdown,
    }
  })
})

const visibleItems = computed(() => {
  if (filterMode.value === 'used') return items.value.filter((item) => item.usedRequests > 0)
  return items.value
})

const usedCount = computed(() => items.value.filter((item) => item.usedRequests > 0).length)

const selectedAccountLabel = computed(() => {
  if (selectedAccount.value === 'all') return ''
  return accountLabelMap.value.get(selectedAccount.value) ?? selectedAccount.value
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
  return item.available && selectedAccount.value === 'all' && item.accountBreakdown.length > 0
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
    return { text: '不可用 (仅限 Ultra)', tone: 'bg-red-500/15 text-red-400' }
  }
  if (item.maxPct >= 100) {
    return { text: '已用尽', tone: 'bg-red-500/15 text-red-400' }
  }
  if (item.maxPct >= 80) {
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
      <div class="mr-auto flex flex-wrap items-baseline gap-x-2.5 gap-y-0.5">
        <h3 class="text-sm font-semibold text-gray-200">模型配额与用量</h3>
        <span v-if="selectedAccount !== 'all'" class="text-xs font-medium text-blue-400">
          当前账号：{{ selectedAccountLabel }}
        </span>
        <span class="text-xs text-gray-500">
          已用 {{ usedCount }} / {{ items.filter((item) => item.available).length }} 个可用模型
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
            单号额度
          </button>
          <button
            type="button"
            role="radio"
            :aria-checked="scaleByPool"
            class="rounded px-2 py-0.5 text-xs transition-colors"
            :class="filterBtnClass(scaleByPool)"
            @click="scaleByPool = true"
          >
            号池总额 (×{{ usableAccountsCount }})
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
            全部 ({{ items.length }})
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
        class="inline-flex max-w-60 items-center gap-1.5 rounded-md border px-2.5 py-1 text-xs transition-colors"
        :class="accountTabClass(selectedAccount === acc.id)"
        @click="selectedAccount = acc.id"
      >
        <span
          class="size-1.5 shrink-0 rounded-full"
          :class="acc.usable ? 'bg-green-500' : 'bg-gray-500'"
        ></span>
        <span v-tooltip.overflow="acc.label" class="min-w-0 truncate">{{ acc.label }}</span>
        <span
          v-if="acc.ultra"
          class="shrink-0 rounded bg-purple-500/20 px-1 py-0.5 text-[10px] font-medium text-purple-300"
        >
          Ultra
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
          ? '当前时间范围内暂无已使用的模型记录'
          : `账号「${selectedAccountLabel}」在当前时间范围内暂无使用记录`
      }}
    </div>

    <div
      v-else
      class="grid grid-cols-1 gap-3 p-4 @min-[36rem]:grid-cols-2 @min-[58rem]:grid-cols-3 @min-[84rem]:grid-cols-5"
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

        <template v-if="item.available">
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

        <div v-else class="py-3 text-xs text-gray-500">当前账户等级无可用配额</div>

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
              <div class="mt-1 h-1 w-full overflow-hidden rounded-full bg-raised">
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
