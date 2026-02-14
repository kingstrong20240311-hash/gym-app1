<script lang="ts" setup>
definePage({
  style: {
    navigationBarTitleText: '学员',
    navigationStyle: 'custom',
  },
})
</script>

<template>
  <view
    class="sticky top-0 z-50 border-b border-[#3b5443]/30 border-b-solid bg-background-dark/95 backdrop-blur-sm"
  >
    <view class="mx-auto max-w-md w-full flex items-center justify-between p-4">
      <view
        class="active:bg-surface-highlight size-10 flex shrink-0 items-center justify-center rounded-full text-white transition-colors"
      >
        <text class="material-symbols-outlined">arrow_back</text>
      </view>
      <h2
        class="flex-1 pr-2 text-center text-lg text-white font-bold leading-tight tracking-wide"
      >
        学员详情
      </h2>
      <view class="w-10 flex items-center justify-end">
        <view
          class="active:bg-surface-highlight size-10 flex cursor-pointer items-center justify-center rounded-full text-white transition-colors"
        >
          <text class="material-symbols-outlined">more_horiz</text>
        </view>
      </view>
    </view>
  </view>
  <main class="mx-auto max-w-md w-full flex flex-col">
    <view class="px-5 pb-2 pt-6">
      <view class="flex flex-row items-center gap-5">
        <view class="relative">
          <view
            class="h-24 w-24 border-2 border-primary/20 rounded-full border-solid bg-cover bg-center bg-no-repeat shadow-lg shadow-primary/5"
            data-alt="Portrait of fitness student Zhang Wei smiling in gym gear"
            style="
              background-image: url('https://lh3.googleusercontent.com/aida-public/AB6AXuBPI54JjJ5d3Gn1GX_Qe7HSzjU_t1NN96GUWwGwNDHN66Wy3jlsElxzmXq8otuQXJ73Y0iStqv8469BGRQqE_idF-uuhK1k_Gyj7EqK_Xl5i1ErhvrE2yA4GeF-GFf-gHzxgB3--mhB6DhfvLBccOvDR97iqwm222a4joIO-DKLTVtUSue_Va4pLzeEvHIFXl3TP5cjfKjuGD1c9ADAOGbemVc4AbtGuCUvSOMR6UpwVRdA4K3F-pNHjtS5wGe-9iMlI_PxByPggWCw');
            "
          />
          <view
            class="absolute bottom-0 right-0 border-2 border-background-dark rounded-full border-solid bg-primary px-2 py-0.5 text-[10px] text-black font-bold"
          >
            VIP
          </view>
        </view>
        <view class="flex flex-1 flex-col justify-center">
          <h1
            class="mb-1 text-2xl text-white font-bold leading-tight tracking-tight"
          >
            张伟 (Zhang Wei)
          </h1>
          <view class="mb-2 flex items-center gap-2">
            <text
              class="inline-flex items-center gap-1 rounded bg-primary/10 px-2 py-0.5 text-xs text-primary font-semibold"
            >
              <text
                class="h-1.5 w-1.5 animate-pulse rounded-full bg-primary"
              />
              状态: 活跃
            </text>
            <text class="text-xs text-text-secondary">Since 2023.09</text>
          </view>
        </view>
      </view>
    </view>
    <view class="px-4 py-4 space-y-3">
      <view
        class="relative overflow-hidden border border-[#3b5443]/50 rounded-xl border-solid bg-surface-dark p-4 shadow-sm"
      >
        <view class="mb-3 flex items-start justify-between">
          <view>
            <h3
              class="text-xs text-text-secondary font-medium tracking-wider uppercase"
            >
              剩余总课时
            </h3>
            <view class="mt-1 flex items-baseline gap-1">
              <text class="text-3xl text-white font-bold font-display">12</text>
              <text class="text-sm text-text-secondary font-normal">节</text>
            </view>
          </view>
          <view class="rounded-lg bg-primary/10 p-2">
            <text class="material-symbols-outlined text-primary">
              pending_actions
            </text>
          </view>
        </view>
        <view class="space-y-2">
          <view
            class="flex cursor-pointer items-center justify-between border border-[#3b5443]/30 rounded border-solid bg-background-dark/80 p-2 text-sm transition-colors hover:border-[#3b5443]"
          >
            <view class="flex items-center gap-2">
              <text class="h-4 w-1 rounded-full bg-primary" />
              <text class="text-gray-300">常规私教课</text>
            </view>
            <text class="text-white font-bold">
              8
              <text class="text-xs text-text-secondary font-normal">
                节
              </text>
            </text>
          </view>
          <view
            class="flex cursor-pointer items-center justify-between border border-[#3b5443]/30 rounded border-solid bg-background-dark/80 p-2 text-sm transition-colors hover:border-[#3b5443]"
          >
            <view class="flex items-center gap-2">
              <text class="h-4 w-1 rounded-full bg-blue-400" />
              <text class="text-gray-300">拉伸/康复课</text>
            </view>
            <text class="text-white font-bold">
              4
              <text class="text-xs text-text-secondary font-normal">
                节
              </text>
            </text>
          </view>
        </view>
      </view>
      <view
        class="overflow-hidden border border-[#3b5443]/50 rounded-xl border-solid bg-surface-dark p-0 shadow-sm"
      >
        <view
          class="bg-surface-highlight/30 flex items-center justify-between border-b border-[#3b5443]/30 border-b-solid px-4 py-3"
        >
          <view class="flex items-center gap-2">
            <text class="material-symbols-outlined text-sm text-primary">
              monitor_heart
            </text>
            <h3 class="text-sm text-white font-bold">
              inBody 身体数据
            </h3>
          </view>
          <text
            class="rounded-full bg-primary/10 px-2 py-0.5 text-[10px] text-primary"
          >
            最新: 10/24
          </text>
        </view>
        <view class="p-4">
          <view class="grid grid-cols-3 mb-4 gap-2">
            <view class="flex flex-col items-center">
              <p class="mb-1 text-[10px] text-text-secondary">
                骨骼肌 (kg)
              </p>
              <p class="text-xl text-white font-bold font-display">
                34.2
              </p>
              <text
                class="mt-1 rounded bg-primary/10 px-1 text-[10px] text-primary font-medium"
              >
                ↑ 0.4
              </text>
            </view>
            <view
              class="flex flex-col items-center border-l border-[#3b5443]/30 border-l-solid"
            >
              <p class="mb-1 text-[10px] text-text-secondary">
                体脂率 (%)
              </p>
              <p class="text-xl text-white font-bold font-display">
                18.5
              </p>
              <text
                class="mt-1 rounded bg-primary/10 px-1 text-[10px] text-primary font-medium"
              >
                ↓ 0.2
              </text>
            </view>
            <view
              class="flex flex-col items-center border-l border-[#3b5443]/30 border-l-solid"
            >
              <p class="mb-1 text-[10px] text-text-secondary">
                体重 (kg)
              </p>
              <p class="text-xl text-white font-bold font-display">
                75.0
              </p>
              <text
                class="mt-1 rounded bg-white/5 px-1 text-[10px] text-text-secondary"
              >
                -
              </text>
            </view>
          </view>
          <view class="grid grid-cols-3 gap-2">
            <view
              class="border border-[#3b5443]/20 rounded border-solid bg-background-dark p-2 text-center"
            >
              <p class="text-[10px] text-text-secondary">
                内脏脂肪
              </p>
              <p class="text-sm text-white font-semibold">
                Level 5
              </p>
            </view>
            <view
              class="border border-[#3b5443]/20 rounded border-solid bg-background-dark p-2 text-center"
            >
              <p class="text-[10px] text-text-secondary">
                基础代谢
              </p>
              <p class="text-sm text-white font-semibold">
                1640
              </p>
            </view>
            <view
              class="border border-[#3b5443]/20 rounded border-solid bg-background-dark p-2 text-center"
            >
              <p class="text-[10px] text-text-secondary">
                BMI
              </p>
              <p class="text-sm text-white font-semibold">
                23.4
              </p>
            </view>
          </view>
        </view>
      </view>
    </view>
    <view class="sticky top-[73px] z-40 bg-background-dark pb-2 pt-2 shadow-sm">
      <view class="flex justify-between border-b border-[#3b5443]/50 border-b-solid px-4">
        <view
          class="flex flex-1 flex-col items-center justify-center border-b-[3px] border-b-primary border-b-solid pb-3 pt-2 text-white transition-colors"
          href="#"
        >
          <p class="text-sm font-bold tracking-wide">
            概览
          </p>
        </view>
        <view
          class="flex flex-1 flex-col items-center justify-center border-b-[3px] border-b-transparent border-b-solid pb-3 pt-2 text-text-secondary transition-colors hover:text-white"
          href="#"
        >
          <p class="text-sm font-medium tracking-wide">
            评估记录
          </p>
        </view>
        <view
          class="flex flex-1 flex-col items-center justify-center border-b-[3px] border-b-transparent border-b-solid pb-3 pt-2 text-text-secondary transition-colors hover:text-white"
          href="#"
        >
          <p class="text-sm font-medium tracking-wide">
            训练历史
          </p>
        </view>
      </view>
    </view>
    <view
      class="flex flex-col gap-6 px-4 py-6"
      style="padding-bottom: calc(9rem + env(safe-area-inset-bottom));"
    >
      <view class="flex flex-col gap-4">
        <view
          class="group flex cursor-pointer items-center justify-between border border-[#3b5443]/50 rounded-2xl border-solid bg-surface-dark p-5 transition-colors hover:border-primary/50"
        >
          <view class="flex items-center gap-4">
            <view
              class="h-12 w-12 flex items-center justify-center rounded-xl bg-primary/10 text-primary transition-colors group-hover:bg-primary group-hover:text-black"
            >
              <text class="material-symbols-outlined">fitness_center</text>
            </view>
            <view>
              <p class="mb-0.5 text-xs text-text-secondary font-medium">
                下一节课
              </p>
              <h4 class="text-base text-white font-bold">
                力量训练 (胸/背)
              </h4>
              <p class="mt-0.5 text-sm text-primary font-semibold">
                10月24日 14:00
              </p>
            </view>
          </view>
          <text
            class="material-symbols-outlined text-text-secondary transition-transform group-hover:translate-x-1"
          >
            chevron_right
          </text>
        </view>
      </view>
      <view>
        <view class="mb-3 flex items-end justify-between px-1">
          <h3 class="text-lg text-white font-bold">
            最近评估
          </h3>
          <text class="text-xs text-text-secondary">FMS 功能性动作筛查</text>
        </view>
        <view
          class="overflow-hidden border border-[#3b5443]/50 rounded-2xl border-solid bg-surface-dark p-0"
        >
          <view class="relative flex">
            <view
              class="w-24 flex shrink-0 flex-col items-center justify-center border-r border-[#3b5443]/50 border-r-solid bg-[#1F2F25] p-4"
            >
              <text class="text-3xl text-primary font-bold">14</text>
              <text class="mt-1 text-xs text-text-secondary">/ 21 分</text>
            </view>
            <view class="min-w-0 flex flex-1 flex-col justify-center p-4">
              <view class="mb-1 flex items-center justify-between">
                <text class="text-white font-bold">2023-10-01</text>
                <text
                  class="rounded bg-white/5 px-1.5 py-0.5 text-xs text-text-secondary"
                >
                  周期中段
                </text>
              </view>
              <view class="no-scrollbar mt-2 flex gap-2 overflow-x-auto pb-1">
                <text
                  class="whitespace-nowrap rounded bg-primary px-1.5 py-0.5 text-[10px] text-black font-bold"
                >
                  深蹲 3
                </text>
                <text
                  class="whitespace-nowrap rounded bg-[#3b5443] px-1.5 py-0.5 text-[10px] text-white font-medium"
                >
                  跨栏步 2
                </text>
                <text
                  class="whitespace-nowrap rounded bg-[#3b5443] px-1.5 py-0.5 text-[10px] text-white font-medium"
                >
                  弓步蹲 2
                </text>
              </view>
              <view class="mt-3 border-t border-[#3b5443]/30 border-t-solid pt-3">
                <view class="mb-2 flex items-center gap-1.5">
                  <text class="material-symbols-outlined text-sm text-red-400">
                    report_problem
                  </text>
                  <text class="text-xs text-red-400 font-bold">
                    风险提示 Risk
                  </text>
                </view>
                <view class="flex flex-wrap gap-2">
                  <text
                    class="border border-red-500/20 rounded border-solid bg-red-500/10 px-2 py-1 text-[10px] text-red-200"
                  >
                    左右侧不平衡
                  </text>
                  <text
                    class="border border-orange-500/20 rounded border-solid bg-orange-500/10 px-2 py-1 text-[10px] text-orange-200"
                  >
                    过度代偿 (腰椎)
                  </text>
                  <text
                    class="border border-orange-500/20 rounded border-solid bg-orange-500/10 px-2 py-1 text-[10px] text-orange-200"
                  >
                    疼痛风险
                  </text>
                </view>
              </view>
            </view>
          </view>
        </view>
      </view>
      <view>
        <view class="mb-3 flex items-end justify-between px-1">
          <h3 class="text-lg text-white font-bold">
            上次训练
          </h3>
          <text class="text-xs text-text-secondary">查看全部</text>
        </view>
        <view
          class="flex flex-col overflow-hidden border border-[#3b5443]/50 rounded-2xl border-solid bg-surface-dark"
        >
          <view
            class="flex items-center justify-between border-b border-[#3b5443]/30 border-b-solid p-4"
          >
            <view class="flex items-center gap-3">
              <view class="h-8 w-1 rounded-full bg-primary" />
              <view>
                <h4 class="text-sm text-white font-bold">
                  背部 &amp; 二头肌
                </h4>
                <p class="text-xs text-text-secondary">
                  9月28日 · 1小时15分钟
                </p>
              </view>
            </view>
            <view class="flex -space-x-2">
              <view
                class="h-8 w-8 border border-surface-dark rounded-full border-solid bg-cover bg-center"
                data-alt="Thumbnail of barbell row exercise"
                style="
                  background-image: url('https://lh3.googleusercontent.com/aida-public/AB6AXuBhviLPYR-h7Ulk355zrousYupugbKY4n8-fIe2RHjEfeT28Uwysfezr8HcE1OdeDnnj8hgi_BhTeaDny_ZExM5XfeM8-xia92A90OYjQZrJf2p1mUWpXQVYmn0OvnCQ5zmDxsfMt7oeHMeQPW-CHN2FUQAeIBu6o8WqcIIRGDuUnXk6HEIywu3n602LWKFKPelDFsoCY8eJjb_2VyypvWvxOcIsrAoxqOew0F0vRmh5AERV9_Zl5hVw8WMVqaPa2fEnO6dDMamsd6Y');
                "
              />
              <view
                class="bg-surface-highlight h-8 w-8 flex items-center justify-center border border-surface-dark rounded-full border-solid text-[10px] text-white font-medium"
              >
                +2
              </view>
            </view>
          </view>
          <view
            class="bg-[#111813] p-3 text-sm text-text-secondary leading-relaxed"
          >
            <text class="mr-1 text-primary font-bold">教练备注:</text>
            硬拉动作模式有明显改善，核心收紧意识增强。建议下周增加 2.5kg
            负重尝试。注意休息。
          </view>
        </view>
      </view>
    </view>
  </main>
  <view
    class="fixed bottom-0 left-0 right-0 z-50 border-t border-[#3b5443]/50 border-t-solid bg-[#111813]/90 backdrop-blur-md pb-safe"
  >
    <view class="mx-auto max-w-md flex items-center gap-3 p-4 pb-8">
      <view
        class="min-w-[60px] flex flex-col items-center justify-center gap-1 text-text-secondary transition-colors active:text-white"
      >
        <text class="material-symbols-outlined text-2xl">calendar_month</text>
        <text class="text-[10px] font-medium">预约</text>
      </view>
      <view
        class="min-w-[60px] flex flex-col items-center justify-center gap-1 text-text-secondary transition-colors active:text-white"
      >
        <text class="material-symbols-outlined text-2xl">clinical_notes</text>
        <text class="text-[10px] font-medium">评估</text>
      </view>
      <view
        class="hover:bg-primary-dark h-12 flex flex-1 items-center justify-center gap-2 rounded-xl bg-primary text-base text-black font-bold shadow-lg shadow-primary/20 transition-all active:scale-[0.98]"
      >
        <text class="material-symbols-outlined">play_circle</text>
        开始上课
      </view>
    </view>
  </view>
</template>
