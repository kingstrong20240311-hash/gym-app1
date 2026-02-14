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
    class="relative mx-auto max-w-md min-h-screen w-full flex flex-col overflow-x-hidden shadow-2xl page-shell dark:bg-background-dark dark:text-white"
  >
    <view
      class="sticky top-0 z-40 border-b border-slate-200 bg-background-light px-4 pb-4 pt-12 backdrop-blur-md dark:border-white/5 dark:bg-background-dark"
    >
      <view class="mb-4 flex items-center justify-between">
        <h1 class="text-2xl font-bold tracking-tight">
          学员列表
        </h1>
        <view
          class="bg-surface-light size-10 flex items-center justify-center border border-slate-200 rounded-full text-primary transition-colors dark:border-white/10 dark:bg-surface-dark hover:bg-slate-50 dark:hover:bg-white/5"
        >
          <text class="material-symbols-outlined">person_add</text>
        </view>
      </view>
      <view class="relative">
        <text
          class="material-symbols-outlined absolute left-3 top-1/2 text-[20px] text-slate-400 -translate-y-1/2"
        >
          search
        </text>
        <input
          class="bg-surface-light h-10 w-full rounded-xl border-none pl-10 pr-4 text-sm ring-1 ring-slate-200 dark:bg-surface-dark placeholder:text-slate-400 focus:ring-2 dark:ring-white/10 focus:ring-primary dark:placeholder:text-slate-500"
          placeholder="搜索姓名、目标..."
          type="text"
        >
      </view>
    </view>
    <view
      class="fixed bottom-24 right-1 top-[180px] z-50 w-6 flex flex-col items-center justify-center gap-1 py-2"
    >
      <view
        class="flex flex-col select-none gap-0.5 text-center text-[10px] text-slate-400 font-bold dark:text-slate-500"
      >
        <text>#</text>
        <text>A</text>
        <text>B</text>
        <text class="text-primary">C</text>
        <text>D</text>
        <text>E</text>
        <text>F</text>
        <text>G</text>
        <text>H</text>
        <text>I</text>
        <text>J</text>
        <text>K</text>
        <text>L</text>
        <text>M</text>
        <text>N</text>
        <text>O</text>
        <text>P</text>
        <text>Q</text>
        <text>R</text>
        <text>S</text>
        <text>T</text>
        <text>U</text>
        <text>V</text>
        <text>W</text>
        <text>X</text>
        <text>Y</text>
        <text>Z</text>
      </view>
    </view>
    <view class="relative flex flex-col gap-6 px-4 py-4 pb-24 pr-8">
      <view class="flex flex-col gap-3">
        <view class="flex items-center justify-between">
          <h3
            class="text-sm text-slate-500 font-bold tracking-wider uppercase dark:text-slate-400"
          >
            待评估学员 (2)
          </h3>
        </view>
        <view
          class="bg-surface-light relative flex items-center gap-3 border-l-4 border-amber-400 rounded-xl p-3 shadow-sm ring-1 ring-slate-100 dark:bg-surface-dark dark:ring-white/5"
        >
          <view class="relative shrink-0">
            <view
              class="size-12 rounded-full bg-slate-200 bg-cover bg-center bg-no-repeat"
              style="
                background-image: url('https://lh3.googleusercontent.com/aida-public/AB6AXuDSLml6Qj9BbGEwHvt5RrhFt92-B5-HxWnP-9R6NU1--yKLPBTCfg-W_vN5Y_835nzkONssbemI3mqMlSW2oOd8vcJYW9Slz89QUW0o-E-59pmbPl33BtukjNPiAQ2bVBFRqzcq3i49dSXLVgK0-mjz_V_M7CzLWsFZ0G4kM5X92-50XOiEjv03x-CBJusshn6PNPlR5_Vv4aqXy2d9GQeunS-T5leV4ajJmeAS75jysopkkvFkogtJVCic222o4V9NSZR6y-zk1jQU');
              "
            />
            <view
              class="absolute size-5 flex items-center justify-center rounded-full bg-amber-400 text-white ring-2 ring-white -bottom-1 -right-1 dark:ring-surface-dark"
            >
              <text class="material-symbols-outlined text-[12px]">
                priority_high
              </text>
            </view>
          </view>
          <view class="flex flex-1 flex-col gap-1">
            <view class="flex items-start justify-between">
              <text class="text-slate-900 font-bold dark:text-white">
                李明远
              </text>
              <text
                class="rounded bg-amber-400/10 px-1.5 py-0.5 text-[10px] text-amber-500 font-bold"
              >
                新学员
              </text>
            </view>
            <view class="flex items-center gap-2 text-xs">
              <text class="text-slate-500 dark:text-slate-400">
                目标: 减脂塑形
              </text>
              <text
                class="h-1 w-1 rounded-full bg-slate-300 dark:bg-slate-600"
              />
              <text class="text-amber-500 font-medium">FMS 未评估</text>
            </view>
          </view>
        </view>
        <view
          class="bg-surface-light relative flex items-center gap-3 border-l-4 border-amber-400 rounded-xl p-3 shadow-sm ring-1 ring-slate-100 dark:bg-surface-dark dark:ring-white/5"
        >
          <view class="relative shrink-0">
            <view
              class="size-12 rounded-full bg-slate-200 bg-cover bg-center bg-no-repeat grayscale-[0.3]"
              style="
                background-image: url('https://lh3.googleusercontent.com/aida-public/AB6AXuCdz3IjwtvqCTYb54nSFmlsl6lNHCkZczIur4m_REL5r1KH3aMYc3WI_QyvNzNueTWQfkvRdvYvlBCSu81z1n_ck9gjDUP4V-s86HP17s2oVaPWRQOrDjefSXi35bLeIsXlfPXNoVzTNNvyy47csipCNuqRTC0Jhgb989GtMHvpe8uuReuzOtzXdl_NKDv4Jq1GumTRds7HvRk4eGKo5tRIsR9PwP5PvNhuOg5orcFop8Zm9YI9n356OTVyyzRowU1oaYdhp_q-_iAF');
              "
            />
          </view>
          <view class="flex flex-1 flex-col gap-1">
            <view class="flex items-start justify-between">
              <text class="text-slate-900 font-bold dark:text-white">张凯</text>
              <text
                class="rounded bg-amber-400/10 px-1.5 py-0.5 text-[10px] text-amber-500 font-bold"
              >
                需复测
              </text>
            </view>
            <view class="flex items-center gap-2 text-xs">
              <text class="text-slate-500 dark:text-slate-400">
                目标: 力量举
              </text>
              <text
                class="h-1 w-1 rounded-full bg-slate-300 dark:bg-slate-600"
              />
              <text class="text-slate-500 font-medium">上次: 90天前</text>
            </view>
          </view>
        </view>
      </view>
      <view class="flex flex-col gap-3">
        <view class="flex items-center justify-between">
          <h3 class="text-sm text-primary font-bold tracking-wider uppercase">
            活跃学员 (12)
          </h3>
        </view>
        <view
          class="bg-surface-light relative flex items-center gap-3 rounded-xl p-3 shadow-sm ring-1 ring-slate-100 dark:bg-surface-dark dark:ring-white/5"
        >
          <view class="relative shrink-0">
            <view
              class="size-12 rounded-full bg-slate-200 bg-cover bg-center bg-no-repeat"
              style="
                background-image: url('https://lh3.googleusercontent.com/aida-public/AB6AXuBMUilkT10CEv_ffZfruztYHUEDi7yYDUWvWp0hJPJAlXpd5F-pGqz2__XNxY_PgVlNmRcspQ-zKxaZ1_ISVDg5VQw9clpcalOz3a5Awql6x5Ma7pDoV7FszVjRa2eg2v21x34T9L4NTHXRiXUafngNqXpQKObtpyDGPamnp6Gda_DG72PXY443ZcJpCSir4DrbR6tvchoVP5QbJVZGxf9gtHgBAvyVKvo45QoO9i-IycQcvP4vgGZav7pNj00Xv09HMuJKuVCkxkvq');
              "
            />
          </view>
          <view class="flex flex-1 flex-col gap-1">
            <view class="flex items-start justify-between">
              <text class="text-slate-900 font-bold dark:text-white">陈静</text>
              <text
                class="rounded bg-primary/10 px-1.5 py-0.5 text-[10px] text-primary font-bold"
              >
                活跃
              </text>
            </view>
            <view class="flex items-center gap-2 text-xs">
              <text
                class="rounded bg-slate-100 px-1.5 py-0.5 text-slate-600 dark:bg-white/5 dark:text-slate-300"
              >
                增肌
              </text>
              <view
                class="flex items-center gap-1 text-slate-700 font-medium dark:text-slate-300"
              >
                <text>FMS: 16分</text>
                <text class="flex items-center text-[10px] text-primary">
                  <text class="material-symbols-outlined mr-0.5 text-[10px]">
                    arrow_upward
                  </text>2
                </text>
              </view>
            </view>
          </view>
        </view>
        <view
          class="bg-surface-light relative flex items-center gap-3 rounded-xl p-3 shadow-sm ring-1 ring-slate-100 dark:bg-surface-dark dark:ring-white/5"
        >
          <view class="relative shrink-0">
            <view
              class="size-12 flex items-center justify-center rounded-full bg-indigo-100 text-lg text-indigo-600 font-bold dark:bg-indigo-900/30 dark:text-indigo-400"
            >
              LD
            </view>
          </view>
          <view class="flex flex-1 flex-col gap-1">
            <view class="flex items-start justify-between">
              <text class="text-slate-900 font-bold dark:text-white">刘东</text>
            </view>
            <view class="flex items-center gap-2 text-xs">
              <text
                class="rounded bg-slate-100 px-1.5 py-0.5 text-slate-600 dark:bg-white/5 dark:text-slate-300"
              >
                体态矫正
              </text>
              <view
                class="flex items-center gap-1 text-slate-700 font-medium dark:text-slate-300"
              >
                <text>FMS: 14分</text>
                <text class="flex items-center text-[10px] text-primary">
                  <text class="material-symbols-outlined mr-0.5 text-[10px]">
                    arrow_upward
                  </text>1
                </text>
              </view>
            </view>
          </view>
        </view>
        <view
          class="bg-surface-light relative flex items-center gap-3 rounded-xl p-3 shadow-sm ring-1 ring-slate-100 dark:bg-surface-dark dark:ring-white/5"
        >
          <view class="relative shrink-0">
            <view
              class="size-12 flex items-center justify-center rounded-full bg-emerald-100 text-lg text-emerald-600 font-bold dark:bg-emerald-900/30 dark:text-emerald-400"
            >
              WZ
            </view>
          </view>
          <view class="flex flex-1 flex-col gap-1">
            <view class="flex items-start justify-between">
              <text class="text-slate-900 font-bold dark:text-white">
                王志强
              </text>
            </view>
            <view class="flex items-center gap-2 text-xs">
              <text
                class="rounded bg-slate-100 px-1.5 py-0.5 text-slate-600 dark:bg-white/5 dark:text-slate-300"
              >
                耐力训练
              </text>
              <view
                class="flex items-center gap-1 text-slate-700 font-medium dark:text-slate-300"
              >
                <text>FMS: 17分</text>
                <text class="flex items-center text-[10px] text-slate-400">
                  <text class="material-symbols-outlined mr-0.5 text-[10px]">
                    remove
                  </text>0
                </text>
              </view>
            </view>
          </view>
        </view>
      </view>
      <view class="flex flex-col gap-3">
        <view class="flex items-center justify-between">
          <h3
            class="text-sm text-slate-500 font-bold tracking-wider uppercase dark:text-slate-400"
          >
            近期未练 (3)
          </h3>
        </view>
        <view
          class="bg-surface-light relative flex items-center gap-3 rounded-xl p-3 opacity-80 shadow-sm ring-1 ring-slate-100 dark:bg-surface-dark dark:ring-white/5"
        >
          <view class="relative shrink-0">
            <view
              class="size-12 rounded-full bg-slate-200 bg-cover bg-center bg-no-repeat grayscale"
              style="
                background-image: url('https://lh3.googleusercontent.com/aida-public/AB6AXuCdz3IjwtvqCTYb54nSFmlsl6lNHCkZczIur4m_REL5r1KH3aMYc3WI_QyvNzNueTWQfkvRdvYvlBCSu81z1n_ck9gjDUP4V-s86HP17s2oVaPWRQOrDjefSXi35bLeIsXlfPXNoVzTNNvyy47csipCNuqRTC0Jhgb989GtMHvpe8uuReuzOtzXdl_NKDv4Jq1GumTRds7HvRk4eGKo5tRIsR9PwP5PvNhuOg5orcFop8Zm9YI9n356OTVyyzRowU1oaYdhp_q-_iAF');
              "
            />
          </view>
          <view class="flex flex-1 flex-col gap-1">
            <view class="flex items-start justify-between">
              <text class="text-slate-600 font-bold dark:text-slate-400">
                赵敏
              </text>
              <text
                class="rounded bg-slate-100 px-1.5 py-0.5 text-[10px] text-slate-500 font-bold dark:bg-white/5"
              >
                14天未练
              </text>
            </view>
            <view class="flex items-center gap-2 text-xs">
              <text class="text-slate-500 dark:text-slate-500">
                目标: 产后恢复
              </text>
              <text
                class="h-1 w-1 rounded-full bg-slate-300 dark:bg-slate-600"
              />
              <view class="flex items-center gap-1 text-slate-500 font-medium">
                <text>FMS: 12分</text>
                <text class="flex items-center text-[10px] text-red-400">
                  <text class="material-symbols-outlined mr-0.5 text-[10px]">
                    arrow_downward
                  </text>1
                </text>
              </view>
            </view>
          </view>
        </view>
      </view>
    </view>
  </view>
</template>
