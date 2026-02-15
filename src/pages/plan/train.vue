<script lang="ts" setup>
import { safeAreaInsets } from '@/utils/systemInfo'

definePage({
  style: {
    navigationBarTitleText: '',
    navigationStyle: 'custom',
  },
})

const safeAreaTop = `${safeAreaInsets?.top ?? 0}px`
</script>

<template>
  <view
    class="relative mx-auto max-w-md min-h-screen w-full flex flex-col overflow-hidden bg-background-light shadow-xl dark:bg-background-dark"
  >
    <header
      class="sticky top-0 z-20 flex items-center justify-between border-b border-gray-200 border-b-solid bg-background-light/95 px-4 py-3 backdrop-blur-sm dark:border-white/10 dark:bg-background-dark/95"
      :style="{ paddingTop: `calc(${safeAreaTop} + 0.75rem)` }"
    >
      <view
        class="h-10 w-10 flex items-center justify-center rounded-full transition-colors hover:bg-black/5 dark:hover:bg-white/10"
      >
        <text
          class="i-material-symbols-arrow-back text-slate-900 dark:text-white"
          style="font-size: 24px"
        />
      </view>
      <h1 class="text-base text-slate-900 font-bold dark:text-white">
        实时训练记录
      </h1>
      <view
        class="flex items-center justify-center rounded-full bg-primary/20 px-3 py-1.5 text-sm text-green-700 font-semibold dark:text-primary"
      >
        帮助
      </view>
    </header>
    <main class="no-scrollbar flex-1 overflow-y-auto pb-24">
      <section class="p-4 pb-2">
        <view class="flex items-center gap-4">
          <view class="relative h-16 w-16 shrink-0">
            <view
              class="h-full w-full border-2 border-primary rounded-full bg-cover bg-center"
              data-alt="Portrait of a female gym member smiling"
              style="
                background-image: url('https://lh3.googleusercontent.com/aida-public/AB6AXuCCre6nBve4p2OAW8pxlYfC7p-CYII4CJCpI6VFpgrhI3YOI5CKQYGXJrDEgTc005D4Go6YIq9BvwKF2c1qBlr8yS4W4pWk4lnf8bZOtSqcLkDOO7bDe8rmKuUq3DryFzot4OHuqcA9BAap5Euzo1h0Tfn6Jin4dzdYVlK72YmLwJwr1pEea-idvMWTvRjpsHOQYJzNZTJmWB8zDrRAf-SfEz2vCKbNWaxCFeKlC7rqSCGdtemBxnfWtkD_R53XxA7iEd0jln3dHwbj');
              "
            />
            <view
              class="absolute bottom-0 right-0 h-5 w-5 flex items-center justify-center border-2 border-background-light rounded-full bg-primary dark:border-background-dark"
            >
              <text
                class="i-material-symbols-check text-[12px] text-black font-bold"
              />
            </view>
          </view>
          <view class="flex flex-col">
            <h2
              class="text-xl text-slate-900 font-bold leading-tight dark:text-white"
            >
              李晓雨
            </h2>
            <view class="mt-1 flex items-center gap-1.5">
              <text
                class="i-material-symbols-fitness-center text-sm text-green-600 dark:text-primary"
              />
              <p class="text-sm text-slate-600 font-medium dark:text-gray-400">
                目标：下肢力量与稳定性
              </p>
            </view>
          </view>
        </view>
      </section>
      <section class="px-4 py-2">
        <view class="mb-2 flex items-end justify-between">
          <text
            class="text-xs text-slate-500 font-semibold tracking-wider uppercase dark:text-gray-400"
          >
            训练进度
          </text>
          <text class="text-sm text-slate-900 font-bold dark:text-white">
            2/6 动作
          </text>
        </view>
        <view
          class="h-2 w-full overflow-hidden rounded-full bg-gray-200 dark:bg-white/10"
        >
          <view
            class="h-full rounded-full bg-primary transition-all duration-500"
            style="width: 33%"
          />
        </view>
      </section>
      <view class="flex flex-col gap-4 p-4">
        <view
          class="flex flex-col overflow-hidden border border-primary/50 rounded-xl border-solid bg-white shadow-sm dark:bg-[#1c271f]"
        >
          <view
            class="flex gap-4 border-b border-gray-100 border-b-solid p-4 dark:border-white/5"
          >
            <view
              class="h-16 w-16 shrink-0 rounded-lg bg-gray-200 bg-cover bg-center dark:bg-white/5"
              data-alt="Man doing a back squat with barbell"
              style="
                background-image: url('https://lh3.googleusercontent.com/aida-public/AB6AXuBb6HJm5nfEloUedD8rOIyCW36rNXlN0U0zOqxwh3TJvTygRZOZmWeSjmwlQi0s9aRIQctesDJHKTg6JVpQCjKLfDyQwfwyXJtg1Shh9s52_OXSXYwumpEwtu63Nz26LGzLjvt2_dfkNoXfT21TargVEDi-obue0fsJQBBA4LK0xOZWFo7oQufu3_U2GUfmjcEGrUaP41GrxQi0Eabml6H1hFW0xfaSuFy8B6PG5Zt592D3JVmiukGeMjhOQORPaHlyeFKCcBhY-6E9');
              "
            />
            <view class="flex flex-1 flex-col justify-center">
              <view class="flex items-start justify-between">
                <text
                  class="mb-1 text-xs text-primary font-bold tracking-wider uppercase"
                >
                  动作 1
                </text>
                <text class="i-material-symbols-check-circle text-primary" />
              </view>
              <h3 class="text-lg text-slate-900 font-bold dark:text-white">
                杠铃深蹲
              </h3>
              <p class="text-xs text-slate-500 dark:text-gray-400">
                目标：3 组 • 8-10 次
              </p>
            </view>
          </view>
          <view class="flex flex-col gap-4 bg-gray-50/50 p-4 dark:bg-white/5">
            <view class="grid grid-cols-3 gap-3">
              <view class="flex flex-col">
                <label
                  class="mb-1.5 block text-center text-xs text-slate-500 font-medium dark:text-gray-400"
                >组数</label>
                <view class="relative flex items-center justify-center">
                  <view
                    class="h-12 w-full flex items-center justify-center border border-gray-200 rounded-lg border-solid bg-gray-100 text-lg text-slate-900 font-bold dark:border-[#3b5443] dark:bg-[#111813]/50 dark:text-white"
                  >
                    1
                  </view>
                </view>
              </view>
              <view class="flex flex-col">
                <label
                  class="mb-1.5 block text-center text-xs text-slate-500 font-medium dark:text-gray-400"
                >重量 (kg)</label>
                <view class="relative flex items-center">
                  <view
                    class="absolute left-0 z-10 h-full w-8 flex items-center justify-center text-slate-400 active:scale-95 hover:text-primary"
                  >
                    <text class="i-material-symbols-remove text-lg" />
                  </view>
                  <input
                    class="h-12 w-full border border-gray-200 rounded-lg border-solid bg-white px-6 text-center text-lg text-slate-900 font-bold outline-none dark:border-[#3b5443] focus:border-primary dark:bg-[#111813] dark:text-white focus:ring-1 focus:ring-primary"
                    type="number"
                    value="60"
                  >
                  <view
                    class="absolute right-0 z-10 h-full w-8 flex items-center justify-center text-slate-400 active:scale-95 hover:text-primary"
                  >
                    <text class="i-material-symbols-add text-lg" />
                  </view>
                </view>
              </view>
              <view class="flex flex-col">
                <label
                  class="mb-1.5 block text-center text-xs text-slate-500 font-medium dark:text-gray-400"
                >次数</label>
                <view class="relative flex items-center">
                  <view
                    class="absolute left-0 z-10 h-full w-8 flex items-center justify-center text-slate-400 active:scale-95 hover:text-primary"
                  >
                    <text class="i-material-symbols-remove text-lg" />
                  </view>
                  <input
                    class="h-12 w-full border border-gray-200 rounded-lg border-solid bg-white px-6 text-center text-lg text-slate-900 font-bold outline-none dark:border-[#3b5443] focus:border-primary dark:bg-[#111813] dark:text-white focus:ring-1 focus:ring-primary"
                    type="number"
                    value="10"
                  >
                  <view
                    class="absolute right-0 z-10 h-full w-8 flex items-center justify-center text-slate-400 active:scale-95 hover:text-primary"
                  >
                    <text class="i-material-symbols-add text-lg" />
                  </view>
                </view>
              </view>
            </view>
            <view
              class="group w-full flex items-center justify-center gap-2 border border-gray-300 rounded-lg border-dashed border-solid bg-gray-50 py-4 transition-colors active:scale-[0.99] dark:border-primary/40 dark:bg-primary/5 hover:bg-primary/10"
            >
              <text
                class="i-material-symbols-videocam text-xl text-slate-400 dark:text-primary group-hover:text-primary"
              />
              <text
                class="text-base text-slate-600 font-bold dark:text-primary group-hover:text-primary"
              >
                上传视频
              </text>
            </view>
          </view>
        </view>
        <view
          class="flex flex-col overflow-hidden border border-transparent rounded-xl border-solid bg-white opacity-90 shadow-sm dark:border-white/5 dark:bg-[#1c271f]"
        >
          <view class="flex gap-4 p-4">
            <view
              class="h-16 w-16 shrink-0 rounded-lg bg-gray-200 bg-cover bg-center dark:bg-white/5"
              data-alt="Person performing a romanian deadlift"
              style="
                background-image: url('https://lh3.googleusercontent.com/aida-public/AB6AXuBGYOZX42HolmPn0kvg8KKH1tLwTuRTC8XPLGbNRh7AAO8DS9W8NUWLNSeRA7UrKZsRXaKJ4k8VUcDtYaf_8tOg-bfMO9OVDuS1609t9zKJMNKO6Q2cBqJzKrg0l50TAi5pnSxfyGW8fVPUBcJFEjgoM37rYgGqjjf2OujOgu74IB7GxNAgX1oUL7aIOM9cIfqQG9ZxmpJ6JZ4zxnlw5yJSpBsK2vPj1-JW8aGpASmkm78O-IgSW1nBJ9kLfGnpKcAdUA34TT7Xa4Vn');
              "
            />
            <view class="flex flex-1 flex-col justify-center">
              <text
                class="mb-1 text-xs text-slate-400 font-bold tracking-wider uppercase dark:text-gray-500"
              >
                动作 2
              </text>
              <h3 class="text-lg text-slate-900 font-bold dark:text-white">
                罗马尼亚硬拉
              </h3>
              <p class="text-xs text-slate-500 dark:text-gray-400">
                目标：3 组 • 10-12 次
              </p>
            </view>
            <view class="w-8 flex items-center justify-center">
              <text
                class="i-material-symbols-expand-more text-gray-300 dark:text-gray-600"
              />
            </view>
          </view>
        </view>
        <view
          class="flex flex-col overflow-hidden border border-transparent rounded-xl border-solid bg-white opacity-90 shadow-sm dark:border-white/5 dark:bg-[#1c271f]"
        >
          <view class="flex gap-4 p-4">
            <view
              class="h-16 w-16 shrink-0 rounded-lg bg-gray-200 bg-cover bg-center dark:bg-white/5"
              data-alt="Person doing lunges with dumbbells"
              style="
                background-image: url('https://lh3.googleusercontent.com/aida-public/AB6AXuDY-9LQKopNvCc9git7PC4_viJzp3BfesX04xRV7PBUcN0zJY3RqAOKd9v6E08Nsku7Sjr_vwoUOyFIRTqbOuucR6GiAYN9TVHaTQq4-P1QDP6GWZfSGxcE9ZYuBuELUXuG63zd5pM1iccnsmnL0l4d17GDqzxEej2c05cf_FlIoD7ynJgOGIs4WVvdJ2lk4T-4Nu-n0vhrrERG-Q836tBfZ8jP9XmSCPrd26NoD-NvYm0gB1LPcF2A1H6kbzv-fSgZUMrfM56FrVe4');
              "
            />
            <view class="flex flex-1 flex-col justify-center">
              <text
                class="mb-1 text-xs text-slate-400 font-bold tracking-wider uppercase dark:text-gray-500"
              >
                动作 3
              </text>
              <h3 class="text-lg text-slate-900 font-bold dark:text-white">
                行走箭步蹲
              </h3>
              <p class="text-xs text-slate-500 dark:text-gray-400">
                目标：3 组 • 20 步
              </p>
            </view>
            <view class="w-8 flex items-center justify-center">
              <text
                class="i-material-symbols-expand-more text-gray-300 dark:text-gray-600"
              />
            </view>
          </view>
        </view>
      </view>
      <section class="mt-2 px-4 py-2">
        <h3 class="mb-3 text-sm text-slate-900 font-bold dark:text-white">
          体态记录
        </h3>
        <view
          class="border border-transparent rounded-xl border-solid bg-white p-4 dark:border-white/5 dark:bg-[#1c271f]"
        >
          <view class="grid grid-cols-3 gap-3">
            <view
              class="aspect-[3/4] flex flex-col items-center justify-center gap-2 border-2 border-gray-300 rounded-lg border-dashed transition-all active:scale-95 dark:border-white/10 hover:border-primary hover:bg-primary/5"
            >
              <text
                class="i-material-symbols-add-a-photo text-3xl text-gray-400 dark:text-gray-500"
              />
              <text class="text-xs text-gray-500 font-medium dark:text-gray-400">
                正面
              </text>
            </view>
            <view
              class="aspect-[3/4] flex flex-col items-center justify-center gap-2 border-2 border-gray-300 rounded-lg border-dashed transition-all active:scale-95 dark:border-white/10 hover:border-primary hover:bg-primary/5"
            >
              <text
                class="i-material-symbols-add-a-photo text-3xl text-gray-400 dark:text-gray-500"
              />
              <text class="text-xs text-gray-500 font-medium dark:text-gray-400">
                侧面
              </text>
            </view>
            <view
              class="aspect-[3/4] flex flex-col items-center justify-center gap-2 border-2 border-gray-300 rounded-lg border-dashed transition-all active:scale-95 dark:border-white/10 hover:border-primary hover:bg-primary/5"
            >
              <text
                class="i-material-symbols-add-a-photo text-3xl text-gray-400 dark:text-gray-500"
              />
              <text class="text-xs text-gray-500 font-medium dark:text-gray-400">
                背面
              </text>
            </view>
          </view>
          <view
            class="mt-4 w-full flex items-center justify-center gap-2 rounded-lg bg-gray-100 py-3 text-slate-600 font-semibold transition-colors dark:bg-white/5 hover:bg-gray-200 dark:text-gray-300 dark:hover:bg-white/10"
          >
            <text class="i-material-symbols-camera-alt text-xl" />
            上传体态照
          </view>
        </view>
      </section>
      <view class="h-8" />
    </main>
    <view
      class="absolute bottom-0 left-0 z-10 w-full from-background-light via-background-light to-transparent bg-gradient-to-t p-4 pt-8 dark:from-background-dark dark:via-background-dark dark:to-transparent"
    >
      <view
        class="w-full flex items-center justify-center gap-2 rounded-xl bg-primary py-4 text-xl text-black font-bold shadow-lg shadow-primary/20 transition-all active:scale-[0.98] hover:bg-green-400"
      >
        <text>结束训练</text>
        <text class="i-material-symbols-check-circle font-bold" />
      </view>
    </view>
  </view>
</template>
