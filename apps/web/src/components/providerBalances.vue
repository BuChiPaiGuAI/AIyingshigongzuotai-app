<template>
  <div v-if="otherProviderBalances.length" class="providerBalances" tabindex="0" aria-label="供应商余额">
    <button v-for="item in otherProviderBalances" :key="item.id" type="button" class="balanceItem" :aria-busy="item.loading" :title="`点击刷新 ${item.label} 余额`" :aria-label="`刷新 ${item.label} 余额`" @click="refreshProviderBalance(item.id)">
      <el-icon v-if="item.loading" class="is-loading" aria-hidden="true"><icon-loader-2 :size="14" /></el-icon>
      <span class="providerLabel">{{ item.label }}</span>
      <span>{{ item.text }}</span>
    </button>
  </div>
</template>

<script setup lang="ts">
import { computed } from "vue";
import { IconLoader2 } from "@tabler/icons-vue";
import { locale } from "@toonflow/i18n/vue";
import { providerBalances, refreshProviderBalance } from "@/lib/providerBilling";

// 有标题栏时放在标题栏，没有标题栏（手机端）时放在画布右上角；两处是同一个组件。
const balanceFormat = computed(() => new Intl.NumberFormat(locale.value, { maximumFractionDigits: 6 }));
// 读取出错或还没读到余额的供应商不显示；此处仅展示第三方供应商余额。
const otherProviderBalances = computed(() => providerBalances.value.flatMap(({ id, label, loading, balance, error }) => id === "toonflow" || !balance || error ? [] : [{
  id, label, loading, text: `${balanceFormat.value.format(Math.min(balance.balance, balance.keyBalance ?? Infinity))} ${balance.unit}`,
}]));
</script>

<style scoped lang="scss">
.providerBalances {
  display: flex;
  flex: none;
  gap: 6px;
  max-width: 520px;
  overflow-x: auto;
  font-variant-numeric: tabular-nums;
  scrollbar-width: none;

  // 一个余额按钮都没有时整块不占位置。
  &:not(:has(.balanceItem)) { display: none; }

  .balanceItem {
    display: flex;
    flex: none;
    align-items: center;
    gap: 6px;
    height: 28px;
    padding: 0 10px;
    color: var(--el-text-color-primary);
    font-family: inherit;
    font-size: 13px;
    white-space: nowrap;
    background: var(--el-fill-color-light);
    border: 1px solid transparent;
    border-radius: 14px;
    cursor: pointer;

    &:hover { background: var(--el-fill-color); }

    .providerLabel {
      color: var(--el-text-color-secondary);
      font-size: 12px;
    }
  }
}
</style>
