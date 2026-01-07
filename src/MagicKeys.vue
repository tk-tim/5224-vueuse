<template>
  <div>
    hello magic keys
  </div>
</template>

<script setup lang="ts">
import { useMagicKeys } from '@vueuse/core';
import { watchEffect } from 'vue';

const { shift, meta, m, d } = useMagicKeys();
watchEffect(() => {
  console.log({ shift: shift.value, meta: meta.value, m: m.value, d: d.value });
});
</script>
