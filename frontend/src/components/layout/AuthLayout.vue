<template>
  <div class="grid min-h-screen lg:grid-cols-[1.15fr_1fr]">
    <!-- 左：品牌面（lg 以上显示） -->
    <section
      class="relative hidden flex-col justify-between overflow-hidden border-r border-gray-100 p-10 lg:flex dark:border-[#2c2216]/60 dark:bg-[#1d150c]"
    >
      <!-- 品牌光晕（琥珀） -->
      <div
        class="pointer-events-none absolute inset-0"
        :style="{ background: 'radial-gradient(680px 420px at 12% -6%, rgba(240,178,100,0.16), transparent 62%), radial-gradient(520px 320px at 88% 108%, rgba(196,122,40,0.10), transparent 65%)' }"
      ></div>
      <!-- 网格纹理 -->
      <div
        class="pointer-events-none absolute inset-0 opacity-70"
        :style="{ backgroundImage: 'linear-gradient(rgba(240,178,100,0.05) 1px, transparent 1px), linear-gradient(90deg, rgba(240,178,100,0.05) 1px, transparent 1px)', backgroundSize: '44px 44px' }"
      ></div>

      <div class="relative z-10 flex items-center gap-2.5">
        <img :src="siteLogo || '/logo.svg'" alt="Logo" class="h-8 w-8 rounded-lg object-contain" />
        <span class="text-[15px] font-semibold tracking-tight">{{ siteName }}</span>
      </div>

      <div class="relative z-10">
        <div class="flex items-center gap-2 font-mono text-xs tracking-[0.12em] text-gray-400 dark:text-[#a3937e]">
          <span class="font-semibold text-primary-600 dark:text-primary-300">02</span>
          <span>/</span>
          <span class="uppercase">Access</span>
          <span>·</span>
          <span class="font-medium text-gray-600 dark:text-[#b3a68f]">{{ siteSubtitle }}</span>
        </div>
        <h1 class="mt-5 max-w-md text-4xl font-bold leading-[1.15] tracking-tight text-gray-900 dark:text-[#f3ede2]">
          {{ t('home.heroSubtitle') }}
        </h1>
        <p class="mt-4 max-w-md text-sm leading-relaxed text-gray-500 dark:text-[#b3a68f]">
          {{ t('home.heroDescription') }}
        </p>

        <!-- 协议 chips -->
        <div class="mt-7 flex flex-wrap items-center gap-2.5">
          <span class="rounded-md border border-gray-200 bg-white px-2.5 py-1 font-mono text-xs text-gray-600 dark:border-[#3a2e1d] dark:bg-[#221a11] dark:text-[#b3a68f]">/v1/messages</span>
          <span class="rounded-md border border-gray-200 bg-white px-2.5 py-1 font-mono text-xs text-gray-600 dark:border-[#3a2e1d] dark:bg-[#221a11] dark:text-[#b3a68f]">/v1/chat/completions</span>
          <span class="rounded-md border border-gray-200 bg-white px-2.5 py-1 font-mono text-xs text-gray-600 dark:border-[#3a2e1d] dark:bg-[#221a11] dark:text-[#b3a68f]">/v1/responses</span>
        </div>

        <!-- 三卖点 -->
        <ul class="mt-9 space-y-4">
          <li class="flex items-center gap-3 text-sm text-gray-600 dark:text-[#b3a68f]">
            <Icon name="bolt" size="md" class="text-primary-600 dark:text-primary-300" />
            {{ t('home.tags.subscriptionToApi') }}
          </li>
          <li class="flex items-center gap-3 text-sm text-gray-600 dark:text-[#b3a68f]">
            <Icon name="shield" size="md" class="text-primary-600 dark:text-primary-300" />
            {{ t('home.tags.stickySession') }}
          </li>
          <li class="flex items-center gap-3 text-sm text-gray-600 dark:text-[#b3a68f]">
            <Icon name="key" size="md" class="text-primary-600 dark:text-primary-300" />
            {{ t('home.tags.realtimeBilling') }}
          </li>
        </ul>
      </div>

      <div class="relative z-10 font-mono text-xs text-gray-400 dark:text-[#a3937e]">
        &copy; {{ currentYear }} {{ siteName }} · {{ t('home.disclaimer') }}
      </div>
    </section>

    <!-- 右：表单面 -->
    <section class="relative flex items-center justify-center p-6 sm:p-10">
      <!-- 移动端顶部品牌（品牌面隐藏时可见） -->
      <div class="absolute left-6 top-6 flex items-center gap-2 lg:hidden">
        <img :src="siteLogo || '/logo.svg'" alt="Logo" class="h-7 w-7 rounded-lg object-contain" />
        <span class="text-sm font-semibold">{{ siteName }}</span>
      </div>

      <div class="w-full max-w-sm">
        <slot />
        <div v-if="$slots.footer" class="mt-6 text-center text-sm">
          <slot name="footer" />
        </div>
        <div class="mt-10 text-center font-mono text-xs text-gray-400 dark:text-[#a3937e]">
          &copy; {{ currentYear }} {{ siteName }}
        </div>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
import { computed, onMounted } from 'vue'
import { useI18n } from 'vue-i18n'
import { useAppStore } from '@/stores'
import Icon from '@/components/icons/Icon.vue'
import { sanitizeUrl } from '@/utils/url'

const { t } = useI18n()
const appStore = useAppStore()

const siteName = computed(() => appStore.siteName || 'Sub2API')
const siteLogo = computed(() => sanitizeUrl(appStore.siteLogo || '', { allowRelative: true, allowDataUrl: true }))
const siteSubtitle = computed(() => appStore.cachedPublicSettings?.site_subtitle || 'Subscription to API Conversion Platform')
const currentYear = computed(() => new Date().getFullYear())

onMounted(() => {
  appStore.fetchPublicSettings()
})
</script>
