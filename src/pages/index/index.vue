<script lang="ts" setup>
import { safeAreaInsets } from '@/utils/systemInfo'

defineOptions({
  name: 'Home',
})
definePage({
  // 使用 type: "home" 属性设置首页，其他页面不需要设置，默认为page
  type: 'home',
  style: {
    // 'custom' 表示开启自定义导航栏，默认 'default'
    navigationStyle: 'custom',
    navigationBarTitleText: '首页',
  },
})

const description = ref(
  'unibest 是一个集成了多种工具和技术的 uniapp 开发模板，由 uniapp + Vue3 + Ts + Vite5 + UnoCss + VSCode 构建，模板具有代码提示、自动格式化、统一配置、代码片段等功能，并内置了许多常用的基本组件和基本功能，让你编写 uniapp 拥有 best 体验。',
)
console.log('index/index 首页打印了')

onLoad(() => {
  console.log('测试 uni API 自动引入: onLoad')
})

const safeAreaTop = `${safeAreaInsets?.top ?? 0}px`
</script>

<template>
  <view
    class="bg-background-light text-slate-900 font-display transition-colors duration-200 dark:bg-background-dark dark:text-white"
  >
    <view
      class="relative mx-auto max-w-md w-full flex flex-col overflow-x-hidden shadow-2xl page-shell"
    >
      <view class="flex flex-col gap-4 p-4 pb-2 pt-6" :style="{ paddingTop: `calc(${safeAreaTop} + 1.5rem)` }">
        <view class="h-12 flex items-center justify-between">
          <view class="flex items-center gap-3">
            <view class="relative">
              <view
                class="size-12 rounded-full bg-cover bg-center bg-no-repeat ring-2 ring-primary/20"
                data-alt="Profile picture of a fitness coach smiling"
                style="
                  background-image: url('https://lh3.googleusercontent.com/aida-public/AB6AXuDSLml6Qj9BbGEwHvt5RrhFt92-B5-HxWnP-9R6NU1--yKLPBTCfg-W_vN5Y_835nzkONssbemI3mqMlSW2oOd8vcJYW9Slz89QUW0o-E-59pmbPl33BtukjNPiAQ2bVBFRqzcq3i49dSXLVgK0-mjz_V_M7CzLWsFZ0G4kM5X92-50XOiEjv03x-CBJusshn6PNPlR5_Vv4aqXy2d9GQeunS-T5leV4ajJmeAS75jysopkkvFkogtJVCic222o4V9NSZR6y-zk1jQU');
                "
              />
              <view
                class="absolute bottom-0 right-0 size-3 border-2 border-background-dark rounded-full bg-primary"
              />
            </view>
            <view class="flex flex-col">
              <text
                class="text-xs text-slate-500 font-medium tracking-wider uppercase dark:text-slate-400"
              >
                日程管理
              </text>
              <text class="text-xl font-bold leading-tight">安德森教练</text>
            </view>
          </view>
          <view class="flex items-center justify-end">
            <view
              class="bg-surface-light relative size-10 flex items-center justify-center border border-slate-200 rounded-full text-slate-600 transition-colors dark:border-white/5 dark:bg-surface-dark hover:bg-slate-100 dark:text-white dark:hover:bg-white/10"
            >
              <text class="i-material-symbols-notifications text-[24px]" />
              <view
                class="absolute right-2 top-2 size-2 rounded-full bg-red-500"
              />
            </view>
          </view>
        </view>
      </view>
      <view class="px-4 pb-2">
        <view class="mb-4 flex items-center justify-between">
          <text class="text-lg text-slate-900 font-bold dark:text-white">
            2023年 10月
          </text>
          <view class="flex gap-2">
            <view
              class="bg-surface-light size-7 flex items-center justify-center border border-slate-200 rounded-full text-slate-500 transition-colors dark:border-white/5 dark:bg-surface-dark hover:text-primary"
            >
              <text class="i-material-symbols-chevron-left text-[16px]" />
            </view>
            <view
              class="bg-surface-light size-7 flex items-center justify-center border border-slate-200 rounded-full text-slate-500 transition-colors dark:border-white/5 dark:bg-surface-dark hover:text-primary"
            >
              <text class="i-material-symbols-chevron-right text-[16px]" />
            </view>
          </view>
        </view>
        <view
          class="bg-surface-light grid grid-cols-7 gap-1.5 border border-slate-200 rounded-2xl p-2 shadow-sm dark:border-white/5 dark:bg-surface-dark"
        >
          <view
            class="flex flex-col items-center gap-1 rounded-xl py-2 text-slate-500 transition-colors hover:bg-slate-100 dark:text-slate-400 dark:hover:bg-white/5"
          >
            <text class="text-[10px] font-medium">周一</text>
            <text class="text-sm font-bold">21</text>
          </view>
          <view
            class="flex flex-col items-center gap-1 rounded-xl py-2 text-slate-500 transition-colors hover:bg-slate-100 dark:text-slate-400 dark:hover:bg-white/5"
          >
            <text class="text-[10px] font-medium">周二</text>
            <text class="text-sm font-bold">22</text>
          </view>
          <view
            class="flex flex-col items-center gap-1 rounded-xl py-2 text-slate-500 transition-colors hover:bg-slate-100 dark:text-slate-400 dark:hover:bg-white/5"
          >
            <text class="text-[10px] font-medium">周三</text>
            <text class="text-sm font-bold">23</text>
          </view>
          <view
            class="flex flex-col scale-105 transform items-center gap-1 rounded-xl bg-primary py-2 text-surface-dark shadow-md shadow-primary/20"
          >
            <text class="text-[10px] font-bold">周四</text>
            <text class="text-sm font-bold">24</text>
          </view>
          <view
            class="flex flex-col items-center gap-1 rounded-xl py-2 text-slate-500 transition-colors hover:bg-slate-100 dark:text-slate-400 dark:hover:bg-white/5"
          >
            <text class="text-[10px] font-medium">周五</text>
            <text class="text-sm font-bold">25</text>
          </view>
          <view
            class="flex flex-col items-center gap-1 rounded-xl py-2 text-slate-500 transition-colors hover:bg-slate-100 dark:text-slate-400 dark:hover:bg-white/5"
          >
            <text class="text-[10px] font-medium">周六</text>
            <text class="text-sm font-bold">26</text>
          </view>
          <view
            class="flex flex-col items-center gap-1 rounded-xl py-2 text-slate-500 transition-colors hover:bg-slate-100 dark:text-slate-400 dark:hover:bg-white/5"
          >
            <text class="text-[10px] font-medium">周日</text>
            <text class="text-sm font-bold">27</text>
          </view>
        </view>
      </view>
      <view class="min-h-0 flex flex-1 flex-col px-4 py-2">
        <view class="flex items-center justify-between pb-3 pt-2">
          <view class="flex items-baseline gap-2">
            <text class="text-lg font-bold leading-tight">10月24日</text>
            <text class="text-xs text-slate-500 font-medium dark:text-slate-400">
              今日 4 节课
            </text>
          </view>
          <view
            class="flex items-center gap-1 text-xs text-primary font-medium hover:text-primary/80"
          >
            <text class="i-material-symbols-add text-sm" />
            新增排课
          </view>
        </view>
        <scroll-view scroll-y class="min-h-0 flex-1">
          <view class="flex flex-col gap-3 pb-2">
            <view
              class="group bg-surface-light relative flex items-center justify-between gap-4 border-l-4 border-primary rounded-xl p-4 shadow-sm dark:bg-surface-dark"
            >
              <view class="flex items-center gap-4">
                <view
                  class="size-14 shrink-0 rounded-full bg-slate-200 bg-cover bg-center bg-no-repeat"
                  data-alt="Portrait of gym member Sarah Jenkins"
                  style="
                    background-image: url('https://lh3.googleusercontent.com/aida-public/AB6AXuBMUilkT10CEv_ffZfruztYHUEDi7yYDUWvWp0hJPJAlXpd5F-pGqz2__XNxY_PgVlNmRcspQ-zKxaZ1_ISVDg5VQw9clpcalOz3a5Awql6x5Ma7pDoV7FszVjRa2eg2v21x34T9L4NTHXRiXUafngNqXpQKObtpyDGPamnp6Gda_DG72PXY443ZcJpCSir4DrbR6tvchoVP5QbJVZGxf9gtHgBAvyVKvo45QoO9i-IycQcvP4vgGZav7pNj00Xv09HMuJKuVCkxkvq');
                  "
                />
                <view class="flex flex-col justify-center">
                  <text class="text-base font-bold leading-tight">莎拉·詹金</text>
                  <text
                    class="text-sm text-slate-500 font-medium leading-normal dark:text-slate-400"
                  >
                    增肌训练
                  </text>
                  <view
                    class="mt-1 w-fit inline-flex items-center gap-1 rounded-md bg-primary/10 px-2 py-0.5 text-xs text-primary font-medium"
                  >
                    <view
                      class="size-1.5 animate-pulse rounded-full bg-primary"
                    />
                    进行中
                  </view>
                </view>
              </view>
              <view class="flex shrink-0 flex-col items-end gap-1">
                <view
                  class="flex items-center gap-1 rounded-md bg-slate-100 px-2 py-1 text-slate-900 dark:bg-white/5 dark:text-white"
                >
                  <text class="i-material-symbols-schedule text-base" />
                  <text class="text-sm font-bold tabular-nums">
                    10:00 - 11:00
                  </text>
                </view>
              </view>
            </view>
            <view
              class="bg-surface-light flex items-center justify-between gap-4 border border-slate-100 rounded-xl p-4 shadow-sm dark:border-white/5 dark:bg-surface-dark"
            >
              <view class="flex items-center gap-4">
                <view
                  class="size-14 shrink-0 rounded-full bg-slate-200 bg-cover bg-center bg-no-repeat grayscale-[0.2]"
                  data-alt="Portrait of gym member Mike Ross"
                  style="
                    background-image: url('https://lh3.googleusercontent.com/aida-public/AB6AXuCdz3IjwtvqCTYb54nSFmlsl6lNHCkZczIur4m_REL5r1KH3aMYc3WI_QyvNzNueTWQfkvRdvYvlBCSu81z1n_ck9gjDUP4V-s86HP17s2oVaPWRQOrDjefSXi35bLeIsXlfPXNoVzTNNvyy47csipCNuqRTC0Jhgb989GtMHvpe8uuReuzOtzXdl_NKDv4Jq1GumTRds7HvRk4eGKo5tRIsR9PwP5PvNhuOg5orcFop8Zm9YI9n356OTVyyzRowU1oaYdhp_q-_iAF');
                  "
                />
                <view class="flex flex-col justify-center">
                  <text class="text-base font-medium leading-tight">麦克·罗斯</text>
                  <text
                    class="text-sm text-slate-500 font-normal leading-normal dark:text-slate-400"
                  >
                    有氧与核心
                  </text>
                </view>
              </view>
              <view class="flex shrink-0 flex-col items-end gap-1">
                <view
                  class="flex items-center gap-1 rounded-md bg-slate-50 px-2 py-1 text-slate-500 dark:bg-white/5 dark:text-slate-300"
                >
                  <text class="i-material-symbols-schedule text-base" />
                  <text class="text-sm font-bold tabular-nums">
                    11:30 - 12:30
                  </text>
                </view>
              </view>
            </view>
            <view
              class="bg-surface-light flex items-center justify-between gap-4 border border-slate-100 rounded-xl p-4 shadow-sm dark:border-white/5 dark:bg-surface-dark"
            >
              <view class="flex items-center gap-4">
                <view
                  class="size-14 flex shrink-0 items-center justify-center rounded-full bg-indigo-100 text-xl text-indigo-600 font-bold dark:bg-indigo-900/30 dark:text-indigo-400"
                >
                  JD
                </view>
                <view class="flex flex-col justify-center">
                  <text class="text-base font-medium leading-tight">约翰·多伊</text>
                  <text
                    class="text-sm text-slate-500 font-normal leading-normal dark:text-slate-400"
                  >
                    康复训练
                  </text>
                </view>
              </view>
              <view class="flex shrink-0 flex-col items-end gap-1">
                <view
                  class="flex items-center gap-1 rounded-md bg-slate-50 px-2 py-1 text-slate-500 dark:bg-white/5 dark:text-slate-300"
                >
                  <text class="i-material-symbols-schedule text-base" />
                  <text class="text-sm font-bold tabular-nums">
                    14:00 - 15:00
                  </text>
                </view>
              </view>
            </view>
            <view
              class="bg-surface-light flex items-center justify-between gap-4 border border-slate-100 rounded-xl p-4 shadow-sm dark:border-white/5 dark:bg-surface-dark"
            >
              <view class="flex items-center gap-4">
                <view
                  class="size-14 flex shrink-0 items-center justify-center rounded-full bg-pink-100 text-xl text-pink-600 font-bold dark:bg-pink-900/30 dark:text-pink-400"
                >
                  AL
                </view>
                <view class="flex flex-col justify-center">
                  <text class="text-base font-medium leading-tight">艾米·李</text>
                  <text
                    class="text-sm text-slate-500 font-normal leading-normal dark:text-slate-400"
                  >
                    HIIT 高强度间歇
                  </text>
                </view>
              </view>
              <view class="flex shrink-0 flex-col items-end gap-1">
                <view
                  class="flex items-center gap-1 rounded-md bg-slate-50 px-2 py-1 text-slate-500 dark:bg-white/5 dark:text-slate-300"
                >
                  <text class="i-material-symbols-schedule text-base" />
                  <text class="text-sm font-bold tabular-nums">
                    16:00 - 17:00
                  </text>
                </view>
              </view>
            </view>
          </view>
        </scroll-view>
      </view>
    </view>
  </view>
</template>
