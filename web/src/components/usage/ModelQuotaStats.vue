<script setup lang="ts">
import { computed, ref } from 'vue'
import { usableAccount } from '@/quota'
import type { Account, UsageReport } from '@/types'
import { useUsageFormat } from './format'

interface ModelQuotaRule {
  model: string
  maxRequests: number
  maxTokens: number
  available: boolean
  note?: string
}

// 图三对应的单账户模型配额配置
const MODEL_QUOTAS: ModelQuotaRule[] = [
  { model: 'gemini-4-argon', maxRequests: 50, maxTokens: 15_000_000, available: true },
  { model: 'gemini-4-neon', maxRequests: 50, maxTokens: 15_000_000, available: true },
  { model: 'gemini-4-hydrogen', maxRequests: 100, maxTokens: 25_000_000, available: true },
  { model: 'gemini-3.1-pro-preview', maxRequests: 50, maxTokens: 13_000_000, available: true },
  { model: 'gemini-3.8-flash', maxRequests: 100, maxTokens: 25_000_000, available: true },
  { model: 'gemini-3.6-flash', maxRequests: 100, maxTokens: 25_000_000, available: true },
  { model: 'gemini-3-flash-preview', maxRequests: 100, maxTokens: 11_000_000, available: true },
  { model: 'gemini-3.5-flash-lite', maxRequests: 100, maxTokens: 25_000_000, available: true },
  { model: 'gemini-3.1-flash-lite', maxRequests: 100, maxTokens: 11_000_000, available: true },
  {
    model: 'gemini-4-carbon',
    maxRequests: 0,
    maxTokens: 0,
    available: false,
    note: '不可用 (仅限 Ultra)',
  },
]

const props = defineProps<{
  report: UsageReport
  accounts: Account[]
  quotaDay: boolean
}>()

const emit = defineEmits<{
  filter: [model: string]
  quotaDay: []
}>()

const { compact, integer } = useUsageFormat()

const filterMode = ref<'all' | 'used'>('all')
const scaleByPool = ref(false)

const usableAccountsCount = computed(() => Math.max(1, props.accounts.filter(usableAccount).length))
const multiplier = computed(() => (scaleByPool.value ? usableAccountsCount.value : 1))

// 从 report.groups.model 提取各模型已用请求次数与 Token 总量
const usageByModel = computed(() => {
  const map = new Map<string, { requests: number; tokens: number }>()
  for (const group of props.report.groups.model ?? []) {
    map.set(group.key, {
      requests: group.requests,
      tokens: group.total_tokens,
    })
  }
  return map
})

const items = computed(() =>
  MODEL_QUOTAS.map((rule) => {
    const used = usageByModel.value.get(rule.model) ?? { requests: 0, tokens: 0 }
    const maxRequests = rule.maxRequests * multiplier.value
    const maxTokens = rule.maxTokens * multiplier.value
    const reqPct =
      rule.available && maxRequests > 0 ? Math.min(100, (used.requests / maxRequests) * 100) : 0
    const tokPct =
      rule.available && maxTokens > 0 ? Math.min(100, (used.tokens / maxTokens) * 100) : 0
    const maxPct = Math.max(reqPct, tokPct)
    return {
      ...rule,
      usedRequests: used.requests,
      usedTokens: used.tokens,
      maxRequests,
      maxTokens,
      reqPct,
      tokPct,
      maxPct,
    }
  }),
)

const visibleItems = computed(() =>
  filterMode.value === 'used' ? items.value.filter((item) => item.usedRequests > 0) : items.value,
)

const usedCount = computed(() => items.value.filter((item) => item.usedRequests > 0).length)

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
    return { text: item.note ?? '不可用', tone: 'bg-red-500/15 text-red-400' }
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
          v-if="usableAccountsCount > 1"
          class="inline-flex rounded-md border border-line bg-canvas p-0.5"
          role="radiogroup"
          aria-label="配额计算口径"
        >
          <button
            type="button"
            role="radio"
            :aria-checked="!scaleByPool"
            class="rounded px-2 py-0.5 text-xs transition-colors"
            :class="!scaleByPool ? 'bg-raised text-white' : 'text-gray-400 hover:text-gray-200'"
            @click="scaleByPool = false"
          >
            单号额度
          </button>
          <button
            type="button"
            role="radio"
            :aria-checked="scaleByPool"
            class="rounded px-2 py-0.5 text-xs transition-colors"
            :class="scaleByPool ? 'bg-raised text-white' : 'text-gray-400 hover:text-gray-200'"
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
            :class="
              filterMode === 'all' ? 'bg-raised text-white' : 'text-gray-400 hover:text-gray-200'
            "
            @click="filterMode = 'all'"
          >
            全部 ({{ items.length }})
          </button>
          <button
            type="button"
            role="radio"
            :aria-checked="filterMode === 'used'"
            class="rounded px-2.5 py-0.5 text-xs transition-colors"
            :class="
              filterMode === 'used' ? 'bg-raised text-white' : 'text-gray-400 hover:text-gray-200'
            "
            @click="filterMode = 'used'"
          >
            仅看已用 ({{ usedCount }})
          </button>
        </div>
      </div>
    </header>

    <div v-if="visibleItems.length === 0" class="px-4 py-8 text-center text-xs text-gray-500">
      当前时间范围内暂无已使用的模型记录
    </div>

    <div
      v-else
      class="grid grid-cols-1 gap-3 p-4 @min-[36rem]:grid-cols-2 @min-[58rem]:grid-cols-3 @min-[84rem]:grid-cols-5"
    >
      <div
        v-for="item in visibleItems"
        :key="item.model"
        class="flex flex-col justify-between rounded-lg border border-line bg-canvas/50 p-3 transition-colors"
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
      </div>
    </div>
  </section>
</template>
