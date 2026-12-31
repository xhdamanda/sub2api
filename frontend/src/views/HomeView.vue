<template>
  <!-- Custom Home Content: Full Page Mode -->
  <div v-if="hasHomeContent" class="min-h-screen">
    <!-- iframe mode -->
    <iframe
      v-if="isHomeContentUrl"
      :src="homeContent.trim()"
      class="h-screen w-full border-0"
      allowfullscreen
    ></iframe>
    <!-- HTML mode - SECURITY: homeContent is admin-only setting, XSS risk is acceptable -->
    <div v-else v-html="homeContent"></div>
  </div>

  <!-- Compact Home Page -->
  <div
    v-else-if="compactHomeEnabled"
    data-testid="compact-home"
    class="flex min-h-screen flex-col bg-gray-50 text-gray-900 dark:bg-dark-950 dark:text-white"
  >
    <header class="border-b border-gray-200 px-4 py-4 sm:px-6 dark:border-dark-800">
      <nav class="mx-auto flex max-w-5xl flex-wrap items-center justify-between gap-3 sm:gap-4">
        <div class="flex min-w-0 flex-1 items-center gap-3">
          <img
            :src="siteLogo || '/logo.svg'"
            alt="Logo"
            class="h-9 w-9 shrink-0 rounded-lg object-contain"
          />
          <span class="min-w-0 truncate text-base font-semibold">{{ siteName }}</span>
        </div>
        <div class="flex max-w-full shrink-0 flex-wrap items-center justify-end gap-2">
          <LocaleSwitcher />
          <a
            v-if="docUrl"
            :href="docUrl"
            target="_blank"
            rel="noopener noreferrer"
            class="flex h-10 w-10 shrink-0 items-center justify-center rounded-lg text-gray-500 hover:bg-gray-100 dark:text-dark-400 dark:hover:bg-dark-800"
            :title="t('home.viewDocs')"
          >
            <Icon name="book" size="md" />
          </a>
          <router-link
            v-if="showModelPlazaEntry"
            to="/model-plaza"
            class="flex h-10 shrink-0 items-center gap-1.5 rounded-lg px-2.5 text-sm font-medium text-gray-500 hover:bg-gray-100 hover:text-gray-700 dark:text-dark-400 dark:hover:bg-dark-800 dark:hover:text-white"
            :title="t('nav.modelPlaza')"
          >
            <Icon name="grid" size="md" />
            <span class="hidden sm:inline">{{ t('nav.modelPlaza') }}</span>
          </router-link>
          <button
            class="flex h-10 w-10 shrink-0 items-center justify-center rounded-lg text-gray-500 hover:bg-gray-100 dark:text-dark-400 dark:hover:bg-dark-800"
            :title="isDark ? t('home.switchToLight') : t('home.switchToDark')"
            @click="toggleTheme"
          >
            <Icon v-if="isDark" name="sun" size="md" />
            <Icon v-else name="moon" size="md" />
          </button>
          <router-link
            :to="isAuthenticated ? dashboardPath : '/login'"
            class="inline-flex min-h-10 shrink-0 items-center justify-center rounded-lg bg-gray-900 px-4 py-2 text-sm font-medium text-white hover:bg-gray-800 dark:bg-white dark:text-gray-900 dark:hover:bg-gray-200"
          >
            {{ isAuthenticated ? t('home.dashboard') : t('home.login') }}
          </router-link>
        </div>
      </nav>
    </header>

    <main class="flex min-w-0 flex-1 items-center justify-center px-4 py-16 sm:px-6">
      <div class="min-w-0 max-w-2xl text-center">
        <img
          :src="siteLogo || '/logo.svg'"
          alt="Logo"
          class="mx-auto mb-6 h-20 w-20 rounded-2xl object-contain"
        />
        <h1 class="[overflow-wrap:anywhere] text-3xl font-bold md:text-4xl">{{ siteName }}</h1>
        <p class="mt-4 whitespace-pre-wrap [overflow-wrap:anywhere] text-base text-gray-600 dark:text-dark-300">{{ siteSubtitle }}</p>
        <router-link
          :to="isAuthenticated ? dashboardPath : '/login'"
          class="mt-8 inline-flex min-h-10 items-center justify-center rounded-lg bg-primary-600 px-5 py-2.5 text-sm font-medium text-white hover:bg-primary-700"
        >
          {{ isAuthenticated ? t('home.goToDashboard') : t('home.login') }}
        </router-link>
      </div>
    </main>

    <footer class="min-w-0 border-t border-gray-200 px-4 py-5 text-center text-sm text-gray-500 [overflow-wrap:anywhere] sm:px-6 dark:border-dark-800 dark:text-dark-400">
      &copy; {{ currentYear }} {{ siteName }}
    </footer>
  </div>

  <!-- Default Home Page — 暖金营销长页（design/sub2api-amber/home.html） -->
  <div class="min-h-screen bg-gray-50 text-gray-900 dark:bg-[#171009] dark:text-[#f3ede2]">
    <!-- 顶部导航 -->
    <header class="sticky top-0 z-30 border-b border-gray-200/70 bg-white/85 backdrop-blur-md dark:border-[#3a2e1d]/60 dark:bg-[#171009]/85">
      <nav class="mx-auto flex h-[60px] max-w-6xl items-center gap-6 px-5">
        <div class="flex shrink-0 items-center gap-2.5">
          <img :src="siteLogo || '/logo.svg'" alt="Logo" class="h-8 w-8 rounded-lg object-contain" />
          <span class="truncate text-[15px] font-semibold tracking-tight">{{ siteName }}</span>
        </div>
        <div class="hidden items-center gap-6 text-sm md:flex">
          <a href="#pricing" class="text-gray-500 transition-colors hover:text-gray-900 dark:text-[#b3a68f] dark:hover:text-white">
            {{ t('nav.modelPlaza') }}
          </a>
          <a href="#faq" class="text-gray-500 transition-colors hover:text-gray-900 dark:text-[#b3a68f] dark:hover:text-white">
            {{ t('home.faq.title') }}
          </a>
          <a
            v-if="docUrl"
            :href="docUrl"
            target="_blank"
            rel="noopener noreferrer"
            class="text-gray-500 transition-colors hover:text-gray-900 dark:text-[#b3a68f] dark:hover:text-white"
          >
            {{ t('home.docs') }}
          </a>
        </div>
        <div class="ml-auto flex shrink-0 items-center gap-2">
          <LocaleSwitcher />
          <button
            class="flex h-9 w-9 items-center justify-center rounded-lg text-gray-500 transition-colors hover:bg-gray-100 dark:text-[#b3a68f] dark:hover:bg-[#2c2216] dark:hover:text-white"
            :title="isDark ? t('home.switchToLight') : t('home.switchToDark')"
            @click="toggleTheme"
          >
            <Icon v-if="isDark" name="sun" size="md" />
            <Icon v-else name="moon" size="md" />
          </button>
          <template v-if="isAuthenticated">
            <router-link
              :to="dashboardPath"
              class="inline-flex h-9 items-center rounded-lg bg-gradient-to-r from-[#f2b264] to-[#d98d3c] px-4 text-sm font-semibold text-[#1f1206] shadow-sm transition-all hover:brightness-105"
            >
              {{ t('home.goToDashboard') }}
            </router-link>
          </template>
          <template v-else>
            <router-link
              to="/login"
              class="hidden h-9 items-center rounded-lg border border-gray-200 px-4 text-sm font-medium text-gray-700 transition-colors hover:bg-gray-100 sm:inline-flex dark:border-[#3a2e1d] dark:text-[#e6dcc8] dark:hover:bg-[#2c2216]"
            >
              {{ t('home.login') }}
            </router-link>
            <router-link
              to="/register"
              class="inline-flex h-9 items-center rounded-lg bg-gradient-to-r from-[#f2b264] to-[#d98d3c] px-4 text-sm font-semibold text-[#1f1206] shadow-sm transition-all hover:brightness-105"
            >
              进入控制台
            </router-link>
          </template>
        </div>
      </nav>
    </header>

    <!-- 01 / GATEWAY hero -->
    <section class="mx-auto max-w-6xl px-5 pb-16 pt-16 md:pt-24">
      <div class="flex items-center gap-2 font-mono text-xs tracking-[0.12em] text-gray-400 dark:text-[#a3937e]">
        <span class="font-semibold text-primary-600 dark:text-primary-300">01</span>
        <span>/</span>
        <span class="uppercase">Gateway</span>
        <span>·</span>
        <span class="font-medium text-gray-600 dark:text-[#b3a68f]">{{ siteSubtitle }}</span>
      </div>
      <h1 class="mt-5 max-w-3xl text-4xl font-bold leading-[1.12] tracking-tight md:text-[52px]">
        {{ t('home.heroSubtitle') }}
      </h1>
      <p class="mt-5 max-w-2xl text-base leading-relaxed text-gray-500 dark:text-[#b3a68f] md:text-lg">
        {{ t('home.heroDescription') }}
      </p>

      <!-- 协议 chips -->
      <div class="mt-7 flex flex-wrap items-center gap-2.5">
        <span class="rounded-md border border-gray-200 bg-white px-2.5 py-1 font-mono text-xs text-gray-600 dark:border-[#3a2e1d] dark:bg-[#221a11] dark:text-[#b3a68f]">/v1/messages</span>
        <span class="rounded-md border border-gray-200 bg-white px-2.5 py-1 font-mono text-xs text-gray-600 dark:border-[#3a2e1d] dark:bg-[#221a11] dark:text-[#b3a68f]">/v1/chat/completions</span>
        <span class="rounded-md border border-gray-200 bg-white px-2.5 py-1 font-mono text-xs text-gray-600 dark:border-[#3a2e1d] dark:bg-[#221a11] dark:text-[#b3a68f]">/v1/responses</span>
        <span class="font-mono text-xs text-gray-400 dark:text-[#a3937e]">Anthropic 原生 · OpenAI 兼容</span>
      </div>

      <!-- CTA -->
      <div class="mt-9 flex flex-wrap gap-3">
        <router-link
          :to="isAuthenticated ? dashboardPath : '/register'"
          class="inline-flex h-11 items-center gap-1.5 rounded-lg bg-gradient-to-r from-[#f2b264] to-[#d98d3c] px-6 text-[15px] font-semibold text-[#1f1206] shadow-md shadow-primary-500/20 transition-all hover:brightness-105 active:scale-[0.98]"
        >
          {{ isAuthenticated ? t('home.goToDashboard') : t('home.getStarted') }}
          <Icon name="arrowRight" size="md" :stroke-width="2" />
        </router-link>
        <a
          href="#pricing"
          class="inline-flex h-11 items-center rounded-lg border border-gray-200 px-6 text-[15px] font-medium text-gray-700 transition-colors hover:bg-gray-100 dark:border-[#3a2e1d] dark:text-[#e6dcc8] dark:hover:bg-[#2c2216]"
        >
          {{ t('nav.modelPlaza') }}
        </a>
      </div>

      <!-- 三卖点 -->
      <div class="mt-10 flex flex-wrap gap-x-7 gap-y-3 border-t border-dashed border-gray-200 pt-5 dark:border-[#3a2e1d]">
        <div class="flex items-center gap-2 font-mono text-xs text-gray-500 dark:text-[#b3a68f]">
          <span class="h-1.5 w-1.5 rounded-full bg-[#85b96d]" />
          {{ t('home.tags.subscriptionToApi') }}
        </div>
        <div class="flex items-center gap-2 font-mono text-xs text-gray-500 dark:text-[#b3a68f]">
          <span class="h-1.5 w-1.5 rounded-full bg-[#85b96d]" />
          {{ t('home.tags.stickySession') }}
        </div>
        <div class="flex items-center gap-2 font-mono text-xs text-gray-500 dark:text-[#b3a68f]">
          <span class="h-1.5 w-1.5 rounded-full bg-[#85b96d]" />
          {{ t('home.tags.realtimeBilling') }}
        </div>
      </div>
    </section>

    <!-- 02 / PRICING 价格入口 -->
    <section id="pricing" class="mx-auto max-w-6xl scroll-mt-20 px-5 pb-14">
      <div class="card p-7 md:p-9">
        <div class="flex items-center gap-2 font-mono text-xs tracking-[0.12em] text-gray-400 dark:text-[#a3937e]">
          <span class="font-semibold text-primary-600 dark:text-primary-300">02</span>
          <span>/</span>
          <span class="uppercase">Pricing</span>
          <span>·</span>
          <span class="font-medium text-gray-600 dark:text-[#b3a68f]">{{ t('nav.modelPlaza') }}</span>
        </div>
        <div class="mt-5 flex flex-col gap-6 lg:flex-row lg:items-center">
          <p class="flex-1 text-sm leading-relaxed text-gray-500 dark:text-[#b3a68f]">
            {{ t('home.heroDescription') }}
          </p>
          <div class="flex shrink-0 flex-wrap gap-3">
            <router-link
              v-if="showModelPlazaEntry"
              to="/model-plaza"
              class="inline-flex h-10 items-center rounded-lg bg-gradient-to-r from-[#f2b264] to-[#d98d3c] px-5 text-sm font-semibold text-[#1f1206] shadow-sm transition-all hover:brightness-105"
            >
              {{ t('nav.modelPlaza') }}
            </router-link>
            <router-link
              to="/purchase"
              class="inline-flex h-10 items-center rounded-lg border border-gray-200 px-5 text-sm font-medium text-gray-700 transition-colors hover:bg-gray-100 dark:border-[#3a2e1d] dark:text-[#e6dcc8] dark:hover:bg-[#2c2216]"
            >
              {{ t('nav.buySubscription') }}
            </router-link>
          </div>
        </div>
      </div>
    </section>

    <!-- 03 / PLATFORMS 支持平台 -->
    <section class="mx-auto max-w-6xl px-5 pb-14">
      <div class="flex items-center gap-2 font-mono text-xs tracking-[0.12em] text-gray-400 dark:text-[#a3937e]">
        <span class="font-semibold text-primary-600 dark:text-primary-300">03</span>
        <span>/</span>
        <span class="uppercase">Platforms</span>
        <span>·</span>
        <span class="font-medium text-gray-600 dark:text-[#b3a68f]">{{ t('home.providers.title') }}</span>
      </div>
      <div class="mt-5 flex flex-wrap gap-3">
        <!-- Claude - Supported -->
        <div class="flex items-center gap-2 rounded-lg border border-gray-200 bg-white px-4 py-2.5 dark:border-[#3a2e1d] dark:bg-[#221a11]">
          <span class="flex h-7 w-7 items-center justify-center rounded-md bg-gradient-to-br from-[#f4bd75] to-[#d98d3c] text-xs font-bold text-[#1f1206]">C</span>
          <span class="text-sm font-medium">{{ t('home.providers.claude') }}</span>
          <span class="rounded bg-primary-100 px-1.5 py-0.5 text-[10px] font-medium text-primary-700 dark:bg-primary-500/15 dark:text-primary-300">{{ t('home.providers.supported') }}</span>
        </div>
        <!-- GPT - Supported -->
        <div class="flex items-center gap-2 rounded-lg border border-gray-200 bg-white px-4 py-2.5 dark:border-[#3a2e1d] dark:bg-[#221a11]">
          <span class="flex h-7 w-7 items-center justify-center rounded-md bg-gradient-to-br from-[#f4bd75] to-[#d98d3c] text-xs font-bold text-[#1f1206]">G</span>
          <span class="text-sm font-medium">GPT</span>
          <span class="rounded bg-primary-100 px-1.5 py-0.5 text-[10px] font-medium text-primary-700 dark:bg-primary-500/15 dark:text-primary-300">{{ t('home.providers.supported') }}</span>
        </div>
        <!-- Gemini - Supported -->
        <div class="flex items-center gap-2 rounded-lg border border-gray-200 bg-white px-4 py-2.5 dark:border-[#3a2e1d] dark:bg-[#221a11]">
          <span class="flex h-7 w-7 items-center justify-center rounded-md bg-gradient-to-br from-[#f4bd75] to-[#d98d3c] text-xs font-bold text-[#1f1206]">G</span>
          <span class="text-sm font-medium">{{ t('home.providers.gemini') }}</span>
          <span class="rounded bg-primary-100 px-1.5 py-0.5 text-[10px] font-medium text-primary-700 dark:bg-primary-500/15 dark:text-primary-300">{{ t('home.providers.supported') }}</span>
        </div>
        <!-- Antigravity - Supported -->
        <div class="flex items-center gap-2 rounded-lg border border-gray-200 bg-white px-4 py-2.5 dark:border-[#3a2e1d] dark:bg-[#221a11]">
          <span class="flex h-7 w-7 items-center justify-center rounded-md bg-gradient-to-br from-[#f4bd75] to-[#d98d3c] text-xs font-bold text-[#1f1206]">A</span>
          <span class="text-sm font-medium">{{ t('home.providers.antigravity') }}</span>
          <span class="rounded bg-primary-100 px-1.5 py-0.5 text-[10px] font-medium text-primary-700 dark:bg-primary-500/15 dark:text-primary-300">{{ t('home.providers.supported') }}</span>
        </div>
        <!-- More - Coming Soon -->
        <div class="flex items-center gap-2 rounded-lg border border-dashed border-gray-200 px-4 py-2.5 opacity-60 dark:border-[#3a2e1d]">
          <span class="flex h-7 w-7 items-center justify-center rounded-md bg-gray-300 text-xs font-bold text-gray-600 dark:bg-[#3a2e1d] dark:text-[#a3937e]">+</span>
          <span class="text-sm font-medium">{{ t('home.providers.more') }}</span>
          <span class="rounded bg-gray-100 px-1.5 py-0.5 text-[10px] font-medium text-gray-500 dark:bg-[#2c2216] dark:text-[#a3937e]">{{ t('home.providers.soon') }}</span>
        </div>
      </div>
    </section>

    <!-- 04 / FAQ 常见问题 -->
    <section id="faq" class="mx-auto max-w-6xl scroll-mt-20 px-5 pb-16">
      <div class="card p-7 md:p-9">
        <div class="flex items-center gap-2 font-mono text-xs tracking-[0.12em] text-gray-400 dark:text-[#a3937e]">
          <span class="font-semibold text-primary-600 dark:text-primary-300">04</span>
          <span>/</span>
          <span class="uppercase">FAQ</span>
          <span>·</span>
          <span class="font-medium text-gray-600 dark:text-[#b3a68f]">{{ t('home.faq.title') }}</span>
        </div>
        <div class="mt-2">
          <div class="border-b border-gray-100 py-5 dark:border-[#2c2216]">
            <p class="flex items-center gap-2.5 text-[15px] font-semibold">
              <span class="font-mono text-primary-600 dark:text-primary-300">Q1</span>
              {{ t('home.faq.q1') }}
            </p>
            <p class="mt-2 max-w-3xl text-sm leading-relaxed text-gray-500 dark:text-[#b3a68f]">{{ t('home.faq.a1') }}</p>
          </div>
          <div class="border-b border-gray-100 py-5 dark:border-[#2c2216]">
            <p class="flex items-center gap-2.5 text-[15px] font-semibold">
              <span class="font-mono text-primary-600 dark:text-primary-300">Q2</span>
              {{ t('home.faq.q2') }}
            </p>
            <p class="mt-2 max-w-3xl text-sm leading-relaxed text-gray-500 dark:text-[#b3a68f]">{{ t('home.faq.a2') }}</p>
          </div>
          <div class="py-5">
            <p class="flex items-center gap-2.5 text-[15px] font-semibold">
              <span class="font-mono text-primary-600 dark:text-primary-300">Q3</span>
              {{ t('home.faq.q3') }}
            </p>
            <p class="mt-2 max-w-3xl text-sm leading-relaxed text-gray-500 dark:text-[#b3a68f]">{{ t('home.faq.a3') }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Footer -->
    <footer class="border-t border-gray-200/70 px-5 py-8 dark:border-[#2c2216]">
      <div class="mx-auto flex max-w-6xl flex-wrap items-center gap-x-6 gap-y-3 text-sm text-gray-400 dark:text-[#a3937e]">
        <span>&copy; {{ currentYear }} {{ siteName }} · {{ t('home.disclaimer') }}</span>
        <div class="ml-auto flex items-center gap-5">
          <a
            v-if="docUrl"
            :href="docUrl"
            target="_blank"
            rel="noopener noreferrer"
            class="transition-colors hover:text-gray-700 dark:hover:text-white"
          >
            {{ t('home.docs') }}
          </a>
          <a
            :href="githubUrl"
            target="_blank"
            rel="noopener noreferrer"
            class="transition-colors hover:text-gray-700 dark:hover:text-white"
          >
            GitHub
          </a>
        </div>
      </div>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import { useI18n } from 'vue-i18n'
import { useAuthStore, useAppStore } from '@/stores'
import LocaleSwitcher from '@/components/common/LocaleSwitcher.vue'
import Icon from '@/components/icons/Icon.vue'
import { sanitizeUrl } from '@/utils/url'
import { FeatureFlags, isFeatureFlagEnabled } from '@/utils/featureFlags'

const { t } = useI18n()

const authStore = useAuthStore()
const appStore = useAppStore()

// Site settings - directly from appStore (already initialized from injected config)
const siteName = computed(() => appStore.cachedPublicSettings?.site_name || appStore.siteName || 'Sub2API')
const siteLogo = computed(() => sanitizeUrl(appStore.cachedPublicSettings?.site_logo || appStore.siteLogo || '', { allowRelative: true, allowDataUrl: true }))
const siteSubtitle = computed(() => appStore.cachedPublicSettings?.site_subtitle || 'AI API Gateway Platform')
const docUrl = computed(() => sanitizeUrl(appStore.cachedPublicSettings?.doc_url || appStore.docUrl || ''))
const homeContent = computed(() => appStore.cachedPublicSettings?.home_content || '')
const hasHomeContent = computed(() => homeContent.value.trim().length > 0)
const compactHomeEnabled = computed(() => appStore.cachedPublicSettings?.compact_home_enabled === true)
const modelPlazaEnabled = computed(() => isFeatureFlagEnabled(FeatureFlags.modelPlaza))

// Check if homeContent is a URL (for iframe display)
const isHomeContentUrl = computed(() => {
  const content = homeContent.value.trim()
  return content.startsWith('http://') || content.startsWith('https://')
})

// Theme
const isDark = ref(document.documentElement.classList.contains('dark'))

// GitHub URL
const githubUrl = 'https://github.com/Wei-Shaw/sub2api'

// Auth state
const isAuthenticated = computed(() => authStore.isAuthenticated)
const modelPlazaRequiresAuth = computed(
  () => appStore.cachedPublicSettings?.model_plaza_require_auth === true,
)
const showModelPlazaEntry = computed(
  () => modelPlazaEnabled.value && (isAuthenticated.value || !modelPlazaRequiresAuth.value),
)
const isAdmin = computed(() => authStore.isAdmin)
const dashboardPath = computed(() => isAdmin.value ? '/admin/dashboard' : '/dashboard')

// Current year for footer
const currentYear = computed(() => new Date().getFullYear())

// Toggle theme
function toggleTheme() {
  isDark.value = !isDark.value
  document.documentElement.classList.toggle('dark', isDark.value)
  localStorage.setItem('theme', isDark.value ? 'dark' : 'light')
}

// Initialize theme
function initTheme() {
  const savedTheme = localStorage.getItem('theme')
  if (
    savedTheme === 'dark' ||
    (!savedTheme && window.matchMedia('(prefers-color-scheme: dark)').matches)
  ) {
    isDark.value = true
    document.documentElement.classList.add('dark')
  }
}

onMounted(() => {
  initTheme()

  // Check auth state
  authStore.checkAuth()

  // Ensure public settings are loaded (will use cache if already loaded from injected config)
  if (!appStore.publicSettingsLoaded) {
    appStore.fetchPublicSettings()
  }
})
</script>
