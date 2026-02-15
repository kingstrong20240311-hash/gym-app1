<script lang="ts" setup>
import type {
  FormInstance,
  FormRules,
} from 'wot-design-uni/components/wd-form/types'
import { LOGIN_PAGE, REGISTER_PAGE } from '@/router/config'
import { useTokenStore } from '@/store/token'
import { isPageTabbar } from '@/tabbar/store'
import { currRoute, ensureDecodeURIComponent, HOME_PAGE } from '@/utils'
import { safeAreaInsets } from '@/utils/systemInfo'

definePage({
  style: {
    navigationBarTitleText: '登录',
    navigationStyle: 'custom',
  },
})

const tokenStore = useTokenStore()
const formRef = ref<FormInstance>()
type LoginType = 'password' | 'code'
const loginType = ref<LoginType>('password')
const form = ref({
  account: '',
  password: '',
  verifyCode: '',
})
const loading = ref(false)
const rememberMe = ref(true)
const safeAreaTop = `${safeAreaInsets?.top ?? 0}px`

const formRules = computed<FormRules>(() => ({
  account: [
    {
      required: true,
      message: '请输入用户名或邮箱',
    },
  ],
  ...(loginType.value === 'password'
    ? {
        password: [
          {
            required: true,
            message: '请输入密码',
          },
        ],
      }
    : {
        verifyCode: [
          {
            required: true,
            message: '请输入验证码',
          },
        ],
      }),
}))

function switchLoginType(type: LoginType) {
  if (loginType.value === type) {
    return
  }
  loginType.value = type
}

function getLoginPayload() {
  const account = form.value.account.trim()
  if (account.includes('@')) {
    return {
      email: account,
      password: form.value.password,
    }
  }
  return {
    username: account,
    password: form.value.password,
  }
}

async function validateLoginForm() {
  // 优先使用组件表单校验；若页面未挂载 wd-form，则降级到手动校验
  const formResult = await formRef.value?.validate()
  if (formResult) {
    return !!formResult.valid
  }

  const account = form.value.account.trim()
  if (!account) {
    uni.showToast({
      title: '请输入用户名或邮箱',
      icon: 'none',
    })
    return false
  }

  if (loginType.value === 'password' && !form.value.password) {
    uni.showToast({
      title: '请输入密码',
      icon: 'none',
    })
    return false
  }

  if (loginType.value === 'code' && !form.value.verifyCode.trim()) {
    uni.showToast({
      title: '请输入验证码',
      icon: 'none',
    })
    return false
  }

  return true
}

function redirectAfterLogin() {
  const { query } = currRoute()
  const redirect = query.redirect
    ? ensureDecodeURIComponent(query.redirect)
    : HOME_PAGE
  const targetUrl = redirect || HOME_PAGE

  if (targetUrl === LOGIN_PAGE) {
    uni.switchTab({ url: HOME_PAGE })
    return
  }

  if (isPageTabbar(targetUrl)) {
    uni.switchTab({ url: targetUrl })
    return
  }

  uni.reLaunch({ url: targetUrl })
}

async function doLogin() {
  if (loading.value) {
    return
  }
  if (tokenStore.hasLogin) {
    redirectAfterLogin()
    return
  }
  const isValid = await validateLoginForm()
  if (!isValid) {
    return
  }
  if (loginType.value === 'code') {
    uni.showToast({
      title: '验证码登录暂未开通',
      icon: 'none',
    })
    return
  }
  try {
    loading.value = true
    await tokenStore.login(getLoginPayload())
    redirectAfterLogin()
  }
  catch (error) {
    console.log('登录失败', error)
  }
  finally {
    loading.value = false
  }
}

function goRegister() {
  uni.navigateTo({
    url: REGISTER_PAGE,
  })
}
</script>

<template>
  <view
    class="login-screen flex flex-col bg-background-light text-slate-900 font-display dark:bg-background-dark dark:text-slate-100"
  >
    <!-- Status Bar Spacer (iOS Style) -->
    <view class="w-full" :style="{ height: safeAreaTop }" />
    <!-- Header Section: Deep Green Gradient -->
    <view class="login-hero relative w-full flex flex-col items-center justify-center overflow-hidden">
      <view class="gradient-bg absolute inset-0" />
      <!-- Abstract Background Pattern -->
      <view class="absolute inset-0 opacity-10">
        <img
          class="h-full w-full object-cover mix-blend-overlay"
          data-alt="Abstract fitness gym background with subtle lighting"
          src="https://lh3.googleusercontent.com/aida-public/AB6AXuCjss6JR6nDIRlk8USOC2DerQCO6K1O1AIMpFa8Qc8HoPCjwq_eLXj4WAH-hlLqauKzohAn14ydxSRViSnNPmvWAcEzv4D62_tK9qPaiAA4PRJjcyRHTY_jIsMwvmgZ4H1_yPN6Lfgp7iSDRuaRxOf2u9fJdjp4xR7h5E4TX9r4PP1XfnQFvHfKP3TExx-BZXIo4d4gjop2LMM3lIIaL5Yv1OWs2UOC7n9oMReO9ZYKEEA7ypdPU8oqVYI3AucvNjtMTrVLuOTu6pD5"
        >
      </view>
      <!-- Logo and Brand -->
      <view class="relative z-10 flex flex-col items-center">
        <view
          class="mb-4 h-16 w-16 flex items-center justify-center rounded-xl bg-primary shadow-lg shadow-primary/20"
        >
          <span class="i-material-symbols-fitness-center text-4xl text-background-dark" />
        </view>
        <h1 class="mb-1 text-2xl text-white font-bold tracking-tight">
          私教管理系统
        </h1>
        <p
          class="text-sm text-primary/70 font-medium tracking-widest uppercase"
        >
          Security Login Center
        </p>
      </view>
    </view>
    <!-- Main Form Area -->
    <view
      class="relative z-20 min-h-0 flex-grow overflow-y-auto rounded-t-[2rem] bg-background-light px-8 pt-10 shadow-2xl -mt-8 dark:bg-background-dark"
    >
      <!-- Login Method Toggle -->
      <view class="mb-8 flex rounded-xl bg-primary/5 p-1 dark:bg-primary/10">
        <view
          class="center flex-1 rounded-lg py-2.5 text-sm transition-all"
          :class="
            loginType === 'password'
              ? 'font-semibold bg-primary text-background-dark shadow-sm'
              : 'font-medium text-slate-500 dark:text-slate-400'
          "
          @click="switchLoginType('password')"
        >
          密码登录
        </view>
        <view
          class="center flex-1 rounded-lg py-2.5 text-sm transition-all"
          :class="
            loginType === 'code'
              ? 'font-semibold bg-primary text-background-dark shadow-sm'
              : 'font-medium text-slate-500 dark:text-slate-400'
          "
          @click="switchLoginType('code')"
        >
          验证码登录
        </view>
      </view>
      <!-- Form Fields -->
      <view class="space-y-5">
        <view>
          <label
            class="mb-2 ml-1 block text-xs text-slate-500 font-bold tracking-wider uppercase dark:text-primary/60"
          >用户名 / 手机号</label>
          <view class="group relative">
            <view
              class="pointer-events-none absolute inset-y-0 left-0 z-0 flex items-center pl-4"
            >
              <span
                class="i-material-symbols-person-outline text-xl text-slate-400 transition-colors dark:text-slate-500 group-focus-within:text-primary"
              />
            </view>
            <input
              v-model.trim="form.account"
              class="relative z-10 block h-12 w-full border border-slate-200 rounded-xl bg-white py-0 pl-11 pr-4 text-slate-900 leading-12 outline-none transition-all dark:border-slate-700/50 focus:border-transparent dark:bg-slate-800/50 dark:text-white focus:ring-2 focus:ring-primary"
              placeholder="请输入您的账号"
              type="text"
            >
          </view>
        </view>
        <view v-if="loginType === 'password'">
          <label
            class="mb-2 ml-1 block text-xs text-slate-500 font-bold tracking-wider uppercase dark:text-primary/60"
          >登录密码</label>
          <view class="group relative">
            <view
              class="pointer-events-none absolute inset-y-0 left-0 z-0 flex items-center pl-4"
            >
              <span
                class="i-material-symbols-lock-outline text-xl text-slate-400 transition-colors dark:text-slate-500 group-focus-within:text-primary"
              />
            </view>
            <input
              v-model="form.password"
              class="relative z-10 block h-12 w-full border border-slate-200 rounded-xl bg-white py-0 pl-11 pr-12 text-slate-900 leading-12 outline-none transition-all dark:border-slate-700/50 focus:border-transparent dark:bg-slate-800/50 dark:text-white focus:ring-2 focus:ring-primary"
              placeholder="请输入密码"
              type="password"
              @confirm="doLogin"
            >
            <view class="absolute inset-y-0 right-0 z-0 flex items-center pr-4">
              <view
                class="text-slate-400 transition-colors dark:text-slate-500 hover:text-primary"
              >
                <span class="i-material-symbols-visibility-off text-xl" />
              </view>
            </view>
          </view>
        </view>
        <view v-else>
          <label
            class="mb-2 ml-1 block text-xs text-slate-500 font-bold tracking-wider uppercase dark:text-primary/60"
          >短信验证码</label>
          <view class="group relative">
            <view
              class="pointer-events-none absolute inset-y-0 left-0 z-0 flex items-center pl-4"
            >
              <span
                class="i-material-symbols-verified-user text-xl text-slate-400 transition-colors dark:text-slate-500 group-focus-within:text-primary"
              />
            </view>
            <input
              v-model.trim="form.verifyCode"
              class="relative z-10 block h-12 w-full border border-slate-200 rounded-xl bg-white py-0 pl-11 pr-4 text-slate-900 leading-12 outline-none transition-all dark:border-slate-700/50 focus:border-transparent dark:bg-slate-800/50 dark:text-white focus:ring-2 focus:ring-primary"
              placeholder="请输入验证码"
              type="text"
              @confirm="doLogin"
            >
          </view>
        </view>
        <!-- Options Row -->
        <view class="flex items-center justify-between py-2">
          <label
            class="group flex cursor-pointer items-center"
            @click="rememberMe = !rememberMe"
          >
            <view class="relative">
              <view
                class="h-5 w-5 rounded transition-colors"
                :class="
                  rememberMe ? 'bg-primary' : 'bg-slate-200 dark:bg-slate-700'
                "
              />
              <span
                class="i-material-symbols-check absolute inset-0 flex items-center justify-center text-base text-white transition-opacity"
                :class="rememberMe ? 'opacity-100' : 'opacity-0'"
              />
            </view>
            <span
              class="ml-2 text-sm text-slate-600 font-medium dark:text-slate-400"
            >记住我</span>
          </label>
          <a
            class="text-sm text-primary font-semibold hover:text-primary/80"
            href="#"
          >忘记密码？</a>
        </view>
        <!-- Login view -->
        <view
          class="mt-4 w-full flex items-center justify-center rounded-xl bg-primary py-4 text-background-dark font-bold shadow-lg shadow-primary/20 transition-all active:scale-[0.98] space-x-2 hover:bg-primary/90"
          @click="doLogin"
        >
          <span class="i-material-symbols-login" />
          <span>{{
            loginType === 'password' ? '立即登录' : '验证码登录'
          }}</span>
        </view>
      </view>
    </view>
    <!-- Contact Support -->
    <view
      class="flex items-center justify-center py-6 text-slate-400 space-x-1 dark:text-slate-600"
    >
      <span class="text-xs">遇到问题？联系</span>
      <view class="text-xs text-primary/80 font-bold">
        技术支持
      </view>
    </view>
    <!-- iOS Home Indicator Spacer -->
    <view class="h-8 w-full" />
  </view>
</template>

<style lang="scss" scoped>
.login-screen {
  height: 100vh;
  height: 100dvh;
  max-height: 100vh;
  overflow: hidden;
}

.login-hero {
  height: clamp(180px, 28vh, 288px);
  flex-shrink: 0;
}

.login-page {
  min-height: 100vh;
  padding: 96rpx 40rpx;
  background: linear-gradient(180deg, #f6f8f6 0%, #eef9f1 100%);
}

.login-panel {
  padding: 40rpx 28rpx;
  border-radius: 24rpx;
  background: #fff;
  box-shadow: 0 12rpx 40rpx rgb(16 24 16 / 8%);
}

.login-header {
  margin-bottom: 20rpx;
}

.title {
  font-size: 44rpx;
  font-weight: 700;
  line-height: 1.3;
  color: #111921;
}

.subtitle {
  margin-top: 8rpx;
  font-size: 24rpx;
  color: #9db8a6;
}

.login-mode-switch {
  display: flex;
  padding: 8rpx;
  margin: 20rpx 0 24rpx;
  background: #f0f8f2;
  border-radius: 999rpx;
}

.mode-item {
  flex: 1;
  padding: 12rpx 0;
  text-align: center;
  font-size: 24rpx;
  color: #6d8a76;
  border-radius: 999rpx;
}

.mode-item.active {
  color: #111921;
  font-weight: 600;
  background: #19e65e;
}

.footer {
  margin-top: 24rpx;
  text-align: center;
}

.link {
  font-size: 24rpx;
  color: #19e65e;
}
</style>
