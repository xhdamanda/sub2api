<template>
  <!-- 01 / FUEL：余额续航大卡（左：余额 + 计费比 + 行动；右：2×2 关键读数） -->
  <div class="card overflow-hidden">
    <div class="grid lg:grid-cols-[1.35fr_1fr]">
      <!-- 左：余额 -->
      <div v-if="!isSimple" class="flex flex-col justify-between p-6 lg:border-r lg:border-gray-100 lg:p-7 lg:dark:border-dark-700">
        <div>
          <div class="flex items-center gap-2 font-mono text-xs tracking-[0.12em] text-gray-400 dark:text-dark-400">
            <span class="font-semibold text-primary-600 dark:text-primary-300">01</span>
            <span>/</span>
            <span class="uppercase">Fuel</span>
            <span>·</span>
            <span class="font-medium text-gray-600 dark:text-dark-300">{{ t('dashboard.balance') }}</span>
          </div>
          <p class="mt-5 text-sm text-gray-500 dark:text-dark-300">{{ t('common.available') }}</p>
          <p class="mt-1 font-mono text-[44px] font-semibold leading-none tracking-tight text-gray-900 tabular-nums dark:text-white">
            <span class="mr-1 align-top text-2xl font-medium text-gray-400 dark:text-dark-400">$</span>{{ formatBalance(balance) }}
          </p>
          <!-- 实际计费 / 官方标准 比率（真缓存按官方倍率折算的直观呈现） -->
          <div class="mt-6 h-1.5 w-full max-w-md overflow-hidden rounded-full bg-gray-100 dark:bg-dark-700">
            <div class="h-full rounded-full bg-gradient-to-r from-[#f2b264] to-[#d98d3c] transition-all duration-500" :style="{ width: saveRatio + '%' }" />
          </div>
          <p class="mt-2 font-mono text-xs text-gray-400 dark:text-dark-400">
            {{ t('dashboard.actual') }} ${{ formatCost(stats?.total_actual_cost || 0) }}
            · {{ t('dashboard.standard') }} ${{ formatCost(stats?.total_cost || 0) }}
          </p>
        </div>
        <div class="mt-7 flex flex-wrap gap-2.5">
          <RouterLink
            to="/purchase"
            class="inline-flex items-center rounded-lg bg-gradient-to-r from-[#f2b264] to-[#d98d3c] px-4 py-2 text-sm font-semibold text-[#1f1206] shadow-sm transition-all hover:brightness-105 active:scale-[0.98]"
          >
            {{ t('nav.buySubscription') }}
          </RouterLink>
          <RouterLink
            to="/redeem"
            class="inline-flex items-center rounded-lg border border-gray-200 px-4 py-2 text-sm font-medium text-gray-700 transition-colors hover:bg-gray-50 dark:border-dark-600 dark:text-dark-200 dark:hover:bg-dark-700"
          >
            {{ t('dashboard.redeemCode') }}
          </RouterLink>
        </div>
      </div>

      <!-- 右：2×2 关键读数（细线分格） -->
      <div class="grid grid-cols-2">
        <div class="border-b border-gray-100 p-5 dark:border-dark-700 lg:p-6">
          <p class="text-xs text-gray-500 dark:text-dark-300">{{ t('dashboard.todayRequests') }}</p>
          <p class="mt-1 font-mono text-2xl font-semibold tabular-nums text-gray-900 dark:text-white">{{ formatNumber(stats?.today_requests || 0) }}</p>
          <p class="mt-1 font-mono text-xs text-gray-400 dark:text-dark-400">{{ t('common.total') }}: {{ formatNumber(stats?.total_requests || 0) }}</p>
        </div>
        <div class="border-b border-gray-100 p-5 dark:border-dark-700 lg:p-6">
          <p class="text-xs text-gray-500 dark:text-dark-300">{{ t('dashboard.todayCost') }}</p>
          <p class="mt-1 font-mono text-2xl font-semibold tabular-nums text-gray-900 dark:text-white" :title="t('dashboard.actual')">${{ formatCost(stats?.today_actual_cost || 0) }}</p>
          <p class="mt-1 font-mono text-xs text-gray-400 dark:text-dark-400" :title="t('dashboard.standard')">{{ t('dashboard.standard') }} ${{ formatCost(stats?.today_cost || 0) }}</p>
        </div>
        <div class="border-gray-100 p-5 dark:border-dark-700 lg:border-r lg:p-6">
          <p class="text-xs text-gray-500 dark:text-dark-300">{{ t('dashboard.todayTokens') }}</p>
          <p class="mt-1 font-mono text-2xl font-semibold tabular-nums text-gray-900 dark:text-white">{{ formatTokens(stats?.today_tokens || 0) }}</p>
          <p class="mt-1 font-mono text-xs text-gray-400 dark:text-dark-400">
            {{ t('dashboard.input') }} {{ formatTokens(stats?.today_input_tokens || 0) }} · {{ t('dashboard.output') }} {{ formatTokens(stats?.today_output_tokens || 0) }}
          </p>
        </div>
        <div class="p-5 lg:p-6">
          <p class="text-xs text-gray-500 dark:text-dark-300">{{ t('dashboard.avgResponse') }}</p>
          <p class="mt-1 font-mono text-2xl font-semibold tabular-nums text-gray-900 dark:text-white">{{ formatDuration(stats?.average_duration_ms || 0) }}</p>
          <p class="mt-1 font-mono text-xs text-gray-400 dark:text-dark-400">RPM {{ formatTokens(stats?.rpm || 0) }} · TPM {{ formatTokens(stats?.tpm || 0) }}</p>
        </div>
      </div>
    </div>
  </div>

  <!-- 02 / QUOTA：按平台拆分 -->
  <div v-if="!isSimple && platformCards.length > 0" class="card mt-4 p-5 lg:p-6">
    <div class="flex items-center justify-between">
      <div class="flex items-center gap-2 font-mono text-xs tracking-[0.12em] text-gray-400 dark:text-dark-400">
        <span class="font-semibold text-primary-600 dark:text-primary-300">02</span>
        <span>/</span>
        <span class="uppercase">Quota</span>
        <span>·</span>
        <span class="font-medium text-gray-600 dark:text-dark-300">{{ t('dashboard.platformBreakdown') }}</span>
      </div>
      <span class="font-mono text-xs text-gray-400 dark:text-dark-400">
        {{ t('dashboard.platformCount', { count: platformCount }) }}
      </span>
    </div>
    <div class="mt-4 grid grid-cols-1 gap-3 sm:grid-cols-2 lg:grid-cols-3">
      <div
        v-for="item in platformCards"
        :key="item.platform"
        data-testid="platform-card"
        :data-platform="item.platform"
        :class="[
          'rounded-xl border p-4',
          item.isOther
            ? 'border-dashed border-gray-300 bg-gray-50 dark:border-dark-500 dark:bg-dark-700/30'
            : 'border-gray-200 dark:border-dark-600'
        ]"
      >
        <div class="flex items-center justify-between gap-2">
          <span class="flex items-center gap-2 text-sm font-semibold text-gray-900 dark:text-white">
            <span class="h-1.5 w-1.5 rounded-full" :class="item.isOther ? 'bg-gray-300 dark:bg-dark-500' : 'bg-[#e8a24a] shadow-[0_0_6px_rgba(232,162,74,0.55)]'" />
            {{ item.isOther ? t('dashboard.platformOther') : platformLabel(item.platform) }}
          </span>
          <span class="font-mono text-sm font-semibold tabular-nums text-gray-900 dark:text-white" :title="t('dashboard.actual')">
            ${{ formatCost(item.total_actual_cost) }}
          </span>
        </div>
        <div class="mt-2.5 space-y-1 text-xs">
          <div class="flex items-center justify-between">
            <span class="text-gray-500 dark:text-dark-300">{{ t('dashboard.todayCost') }}</span>
            <span class="font-mono tabular-nums text-gray-900 dark:text-white">${{ formatCost(item.today_actual_cost) }}</span>
          </div>
          <div class="flex items-center justify-between">
            <span class="text-gray-500 dark:text-dark-300">{{ t('dashboard.requests') }}</span>
            <span class="font-mono tabular-nums text-gray-600 dark:text-dark-300">
              {{ item.total_requests > 0 ? formatNumber(item.total_requests) : '-' }}
            </span>
          </div>
          <div class="flex items-center justify-between">
            <span class="text-gray-500 dark:text-dark-300">{{ t('dashboard.tokens') }}</span>
            <span class="font-mono tabular-nums text-gray-600 dark:text-dark-300">
              {{ item.total_tokens > 0 ? formatTokens(item.total_tokens) : '-' }}
            </span>
          </div>
        </div>

        <!-- Quota 区：仅当 quota 配置存在、非 __other__ 且至少有一个窗口配了 limit 时显示 -->
        <div v-if="hasAnyLimit(item.quota) && !item.isOther" class="mt-3 space-y-1.5 border-t border-gray-100 pt-2.5 dark:border-dark-700">
          <p class="font-mono text-[10px] uppercase tracking-wide text-gray-400 dark:text-dark-400">
            {{ t('dashboard.platformQuota.title') }}
          </p>
          <template v-for="w in (['daily', 'weekly', 'monthly'] as const)" :key="w">
            <div v-if="quotaVal(item.quota, `${w}_limit_usd`) != null" class="space-y-0.5">
              <!-- limit=0：完全禁用 -->
              <template v-if="(quotaVal(item.quota, `${w}_limit_usd`) as number) === 0">
                <div class="flex items-center justify-between text-xs">
                  <span class="text-gray-600 dark:text-dark-300">{{ t(`dashboard.platformQuota.${w}`) }}</span>
                  <span class="font-mono text-red-500">{{ t('dashboard.platformQuota.disabled') }}</span>
                </div>
                <div class="h-1.5 w-full overflow-hidden rounded-full bg-gray-200 dark:bg-dark-700">
                  <div class="h-full w-full rounded-full bg-red-500" />
                </div>
              </template>
              <!-- limit>0：正常用量进度条 -->
              <template v-else>
                <div class="flex items-center justify-between text-xs">
                  <span class="text-gray-600 dark:text-dark-300">{{ t(`dashboard.platformQuota.${w}`) }}</span>
                  <span class="font-mono tabular-nums text-gray-700 dark:text-dark-200">
                    ${{ formatUsd((quotaVal(item.quota, `${w}_usage_usd`) as number) ?? 0) }} / ${{ formatUsd(quotaVal(item.quota, `${w}_limit_usd`) as number) }}
                  </span>
                </div>
                <div class="h-1.5 w-full overflow-hidden rounded-full bg-gray-200 dark:bg-dark-700">
                  <div
                    class="h-full rounded-full transition-all"
                    :class="quotaBarClass(calcPercent((quotaVal(item.quota, `${w}_usage_usd`) as number) ?? 0, quotaVal(item.quota, `${w}_limit_usd`) as number))"
                    :style="{ width: calcPercent((quotaVal(item.quota, `${w}_usage_usd`) as number) ?? 0, quotaVal(item.quota, `${w}_limit_usd`) as number) + '%' }"
                  />
                </div>
                <p v-if="quotaVal(item.quota, `${w}_window_resets_at`)" class="font-mono text-[10px] text-gray-400 dark:text-dark-400">
                  {{ t('dashboard.platformQuota.resetsAt', { time: formatResetTime(quotaVal(item.quota, `${w}_window_resets_at`) as string) }) }}
                </p>
              </template>
            </div>
          </template>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import { useI18n } from 'vue-i18n'
import type { PlatformDashboardStats, UserDashboardStats as UserStatsType } from '@/api/usage'
import type { PlatformQuotaItem } from '@/types'

interface FusedPlatformCard {
  platform: string
  total_actual_cost: number
  today_actual_cost: number
  total_requests: number
  total_tokens: number
  isOther?: boolean
  quota?: PlatformQuotaItem
}

const props = defineProps<{
  stats: UserStatsType
  balance: number
  isSimple: boolean
  platformQuotas?: PlatformQuotaItem[] | null
}>()
const { t } = useI18n()

// 01/FUEL 比率条：累计实际计费占官方标准的比例（真缓存折算省费的直观呈现）
const saveRatio = computed(() => {
  const std = props.stats?.total_cost || 0
  const act = props.stats?.total_actual_cost || 0
  if (!std || std <= 0) return 0
  return Math.min(100, Math.max(0, Math.round((act / std) * 100)))
})

const PLATFORM_LABELS: Record<string, string> = {
  anthropic: 'Claude',
  openai: 'OpenAI',
  gemini: 'Gemini',
  antigravity: 'Antigravity',
  grok: 'Grok',
  kimi: 'Kimi',
  zhipu: 'Zhipu GLM',
  deepseek: 'DeepSeek',
  minimax: 'MiniMax',
  typesafe: 'TypeSafe / Jev',
}

const platformLabel = (p: string) => PLATFORM_LABELS[p] ?? p

// 处理"各平台之和 < 总值"的差值：后端按平台聚合时过滤了无法归属平台的行
// （group 与 account 都缺 platform）。这里把差值作为"其他"卡片显式展示，
// 避免 Row 1 总值与 Row 3 平台拆分加总对不上、用户困惑。
const OTHER_THRESHOLD = 0.0001
const platformCards = computed<FusedPlatformCard[]>(() => {
  // 建立 by_platform Map
  const byPlat = new Map<string, PlatformDashboardStats>()
  for (const item of props.stats?.by_platform ?? []) byPlat.set(item.platform, item)

  // 建立 quota Map。三档全空的记录不产生卡片，挂到卡片上也不渲染配额区。
  const byQuota = new Map<string, PlatformQuotaItem>()
  for (const q of props.platformQuotas ?? []) byQuota.set(q.platform, q)

  // 卡片集合 = 有用量的平台 ∪ 至少配置了一档限额的平台。
  // 三档全空的限额记录等价于不限额，不单独产生卡片。
  // 后端 by_platform / quota 接口均不会返回 platform='__other__'，
  // 无需显式排除；__other__ 由下方差值补差逻辑单独追加。
  const platforms = new Set<string>(byPlat.keys())
  for (const [platform, q] of byQuota) {
    if (hasAnyLimit(q)) platforms.add(platform)
  }

  const PLATFORM_ORDER = ['anthropic', 'openai', 'gemini', 'antigravity', 'grok', 'typesafe']
  const cards: FusedPlatformCard[] = []

  for (const p of platforms) {
    const stat = byPlat.get(p)
    cards.push({
      platform: p,
      total_actual_cost: stat?.total_actual_cost ?? 0,
      today_actual_cost: stat?.today_actual_cost ?? 0,
      total_requests: stat?.total_requests ?? 0,
      total_tokens: stat?.total_tokens ?? 0,
      quota: byQuota.get(p),
    })
  }

  // 排序：按 PLATFORM_ORDER，未知平台按名称排序
  cards.sort((a, b) => {
    const ai = PLATFORM_ORDER.indexOf(a.platform)
    const bi = PLATFORM_ORDER.indexOf(b.platform)
    if (ai === -1 && bi === -1) return a.platform.localeCompare(b.platform)
    if (ai === -1) return 1
    if (bi === -1) return -1
    return ai - bi
  })

  // __other__ 补差逻辑：只对 by_platform 有 usage 数据的总和计算
  const total = props.stats?.total_actual_cost ?? 0
  const today = props.stats?.today_actual_cost ?? 0
  const sumTotal = cards.reduce((s, c) => s + c.total_actual_cost, 0)
  const sumToday = cards.reduce((s, c) => s + c.today_actual_cost, 0)
  const diffTotal = Math.max(0, total - sumTotal)
  const diffToday = Math.max(0, today - sumToday)

  if (diffTotal > OTHER_THRESHOLD || diffToday > OTHER_THRESHOLD) {
    cards.push({
      platform: '__other__',
      total_actual_cost: diffTotal,
      today_actual_cost: diffToday,
      total_requests: 0,
      total_tokens: 0,
      isOther: true,
    })
  }

  return cards
})

// 标题右侧的平台计数 = 实际渲染的平台卡片数，不含"其他"差额卡。
const platformCount = computed(() => platformCards.value.filter((c) => !c.isOther).length)

// Quota helpers

type QuotaWindow = 'daily' | 'weekly' | 'monthly'
type QuotaField = `${QuotaWindow}_limit_usd` | `${QuotaWindow}_usage_usd` | `${QuotaWindow}_window_resets_at`

function quotaVal(q: PlatformQuotaItem | undefined, key: QuotaField): PlatformQuotaItem[QuotaField] {
  return q?.[key]
}

function hasAnyLimit(q: PlatformQuotaItem | undefined): boolean {
  if (!q) return false
  return q.daily_limit_usd != null || q.weekly_limit_usd != null || q.monthly_limit_usd != null
}

function calcPercent(usage: number, limit: number): number {
  if (!limit || limit <= 0) return 0
  return Math.min(100, Math.max(0, Math.round((usage / limit) * 100)))
}

function quotaBarClass(p: number): string {
  if (p >= 95) return 'bg-red-500'
  if (p >= 75) return 'bg-amber-500'
  return 'bg-green-500'
}

// 与 formatBalance 一致使用 Intl.NumberFormat 做半偶舍入，避免 toFixed 在不同 JS 引擎
// 下偶发截断而非四舍五入（与后端展示精度不一致）。
const usdFormatter = new Intl.NumberFormat('en-US', {
  minimumFractionDigits: 2,
  maximumFractionDigits: 2,
})
function formatUsd(n: number): string {
  if (!Number.isFinite(n)) return '0.00'
  return usdFormatter.format(n)
}

function formatResetTime(iso: string | null | undefined): string {
  if (!iso) return ''
  const d = new Date(iso)
  if (Number.isNaN(d.getTime())) return iso
  return d.toLocaleString(undefined, {
    month: 'numeric',
    day: 'numeric',
    hour: '2-digit',
    minute: '2-digit',
    hour12: false,
  })
}

const formatBalance = (b: number) =>
  new Intl.NumberFormat('en-US', {
    minimumFractionDigits: 2,
    maximumFractionDigits: 2
  }).format(b)

const formatNumber = (n: number) => n.toLocaleString()
const formatCost = (c: number) => c.toFixed(4)
const formatTokens = (t: number) => {
  if (t >= 1_000_000) return `${(t / 1_000_000).toFixed(1)}M`
  if (t >= 1000) return `${(t / 1000).toFixed(1)}K`
  return t.toString()
}
const formatDuration = (ms: number) => ms >= 1000 ? `${(ms / 1000).toFixed(2)}s` : `${ms.toFixed(0)}ms`
</script>
