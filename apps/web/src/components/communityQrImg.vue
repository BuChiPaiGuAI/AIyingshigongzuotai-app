<template>
  <img class="communityQrImg" :src="communityQr" :style="{ width: `${size}px`, height: `${size}px` }" alt="联系二维码" />
</template>

<script setup lang="ts">
import communityQr from "@/assets/communityQr.jpg";

withDefaults(defineProps<{ size?: number }>(), { size: 192 });
</script>

<style scoped lang="scss">
.communityQrImg {
  display: block;
  flex: none;
  object-fit: contain;
  background: #ffffff;
}
</style>
