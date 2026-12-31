<template>
  <AppLayout>
    <div
      data-testid="profile-shell"
      class="mx-auto grid max-w-[1100px] gap-6 lg:grid-cols-[208px_1fr] lg:items-start"
    >
      <!-- 左：锚点子导航（lg 以上显示） -->
      <nav class="hidden lg:sticky lg:top-24 lg:block">
        <div class="font-mono text-[12px] uppercase tracking-[0.1em] text-gray-400 dark:text-dark-400">
          {{ t('nav.profile') }}
        </div>
        <div class="mt-3 flex flex-col gap-1">
          <a
            href="#profile-basic"
            class="group flex items-center gap-2.5 rounded-lg px-3 py-2 text-sm text-gray-500 transition-colors hover:bg-gray-100 hover:text-gray-900 dark:text-dark-300 dark:hover:bg-dark-800 dark:hover:text-white"
          >
            <span class="font-mono text-xs font-semibold text-primary-600 dark:text-primary-300">01</span>
            {{ t('nav.profile') }}
          </a>
          <a
            href="#profile-security"
            class="group flex items-center gap-2.5 rounded-lg px-3 py-2 text-sm text-gray-500 transition-colors hover:bg-gray-100 hover:text-gray-900 dark:text-dark-300 dark:hover:bg-dark-800 dark:hover:text-white"
          >
            <span class="font-mono text-xs font-semibold text-primary-600 dark:text-primary-300">02</span>
            {{ t('auth.passwordLabel') }}
          </a>
          <a
            href="#profile-notify"
            class="group flex items-center gap-2.5 rounded-lg px-3 py-2 text-sm text-gray-500 transition-colors hover:bg-gray-100 hover:text-gray-900 dark:text-dark-300 dark:hover:bg-dark-800 dark:hover:text-white"
          >
            <span class="font-mono text-xs font-semibold text-primary-600 dark:text-primary-300">03</span>
            {{ t('nav.profile') }}
          </a>
        </div>
      </nav>

      <!-- 右：分组卡片流 -->
      <div class="min-w-0 space-y-6">
        <!-- 01 基本资料 -->
        <section id="profile-basic" class="scroll-mt-24 space-y-6">
          <div class="flex items-center gap-2 font-mono text-xs tracking-[0.12em] text-gray-400 dark:text-dark-400">
            <span class="font-semibold text-primary-600 dark:text-primary-300">01</span>
            <span>/</span>
            <span class="uppercase">Profile</span>
            <span>·</span>
            <span class="font-medium text-gray-600 dark:text-dark-300">{{ t('nav.profile') }}</span>
          </div>
          <ProfileInfoCard
            :user="user"
            :linuxdo-enabled="linuxdoOAuthEnabled"
            :dingtalk-enabled="dingtalkOAuthEnabled"
            :oidc-enabled="oidcOAuthEnabled"
            :oidc-provider-name="oidcOAuthProviderName"
            :wechat-enabled="wechatOAuthEnabled"
            :wechat-open-enabled="wechatOAuthOpenEnabled"
            :wechat-mp-enabled="wechatOAuthMPEnabled"
          />

          <div
            v-if="contactInfo"
            class="card border-primary-200 bg-primary-50 p-6 dark:bg-primary-900/20"
          >
            <div class="flex items-center gap-4">
              <div class="rounded-xl bg-primary-100 p-3 text-primary-600">
                <Icon name="chat" size="lg" />
              </div>
              <div>
                <h3 class="font-semibold text-primary-800 dark:text-primary-200">
                  {{ t('common.contactSupport') }}
                </h3>
                <p class="text-sm font-medium">{{ contactInfo }}</p>
              </div>
            </div>
          </div>
        </section>

        <!-- 02 安全 -->
        <section id="profile-security" class="scroll-mt-24 space-y-6">
          <div class="flex items-center gap-2 font-mono text-xs tracking-[0.12em] text-gray-400 dark:text-dark-400">
            <span class="font-semibold text-primary-600 dark:text-primary-300">02</span>
            <span>/</span>
            <span class="uppercase">Security</span>
            <span>·</span>
            <span class="font-medium text-gray-600 dark:text-dark-300">{{ t('auth.passwordLabel') }}</span>
          </div>
          <ProfilePasswordForm />
          <ProfileTotpCard />
          <ProfilePasskeyCard :enabled="passkeyEnabled" />
        </section>

        <!-- 03 通知 -->
        <section id="profile-notify" class="scroll-mt-24 space-y-6">
          <div class="flex items-center gap-2 font-mono text-xs tracking-[0.12em] text-gray-400 dark:text-dark-400">
            <span class="font-semibold text-primary-600 dark:text-primary-300">03</span>
            <span>/</span>
            <span class="uppercase">Notify</span>
            <span>·</span>
            <span class="font-medium text-gray-600 dark:text-dark-300">{{ t('nav.profile') }}</span>
          </div>
          <ProfileBalanceNotifyCard
            v-if="user && balanceLowNotifyEnabled"
            :enabled="user.balance_notify_enabled ?? true"
            :threshold="user.balance_notify_threshold"
            :extra-emails="user.balance_notify_extra_emails ?? []"
            :system-default-threshold="systemDefaultThreshold"
            :user-email="user.email"
          />
        </section>
      </div>
    </div>
  </AppLayout>
</template>

<script setup lang="ts">
import { computed, onMounted, ref } from 'vue'
import { useI18n } from 'vue-i18n'
import { Icon } from '@/components/icons'
import AppLayout from '@/components/layout/AppLayout.vue'
import ProfileBalanceNotifyCard from '@/components/user/profile/ProfileBalanceNotifyCard.vue'
import ProfileInfoCard from '@/components/user/profile/ProfileInfoCard.vue'
import ProfilePasswordForm from '@/components/user/profile/ProfilePasswordForm.vue'
import ProfileTotpCard from '@/components/user/profile/ProfileTotpCard.vue'
import ProfilePasskeyCard from '@/components/user/profile/ProfilePasskeyCard.vue'
import { isWeChatWebOAuthEnabled } from '@/api/auth'
import { useAppStore } from '@/stores/app'
import { useAuthStore } from '@/stores/auth'

const { t } = useI18n()
const appStore = useAppStore()
const authStore = useAuthStore()
const user = computed(() => authStore.user)

const contactInfo = ref('')
const balanceLowNotifyEnabled = ref(false)
const systemDefaultThreshold = ref(0)
const linuxdoOAuthEnabled = ref(false)
const dingtalkOAuthEnabled = ref(false)
const wechatOAuthEnabled = ref(false)
const wechatOAuthOpenEnabled = ref<boolean | undefined>(undefined)
const wechatOAuthMPEnabled = ref<boolean | undefined>(undefined)
const oidcOAuthEnabled = ref(false)
const oidcOAuthProviderName = ref('OIDC')
const passkeyEnabled = ref(false)

onMounted(async () => {
  const profileRefresh = authStore.refreshUser().catch((error) => {
    console.error('Failed to refresh profile:', error)
  })

  const settingsLoad = appStore.fetchPublicSettings()
    .then((settings) => {
      if (!settings) {
        return
      }
      contactInfo.value = settings.contact_info || ''
      balanceLowNotifyEnabled.value = settings.balance_low_notify_enabled ?? false
      systemDefaultThreshold.value = settings.balance_low_notify_threshold ?? 0
      linuxdoOAuthEnabled.value = settings.linuxdo_oauth_enabled ?? false
      dingtalkOAuthEnabled.value = settings.dingtalk_oauth_enabled ?? false
      wechatOAuthEnabled.value = isWeChatWebOAuthEnabled(settings)
      wechatOAuthOpenEnabled.value = typeof settings.wechat_oauth_open_enabled === 'boolean'
        ? settings.wechat_oauth_open_enabled
        : undefined
      wechatOAuthMPEnabled.value = typeof settings.wechat_oauth_mp_enabled === 'boolean'
        ? settings.wechat_oauth_mp_enabled
        : undefined
      oidcOAuthEnabled.value = settings.oidc_oauth_enabled ?? false
      oidcOAuthProviderName.value = settings.oidc_oauth_provider_name || 'OIDC'
      passkeyEnabled.value = settings.passkey_enabled === true
    })
    .catch((error) => {
      console.error('Failed to load public settings:', error)
    })

  await Promise.allSettled([profileRefresh, settingsLoad])
})
</script>
