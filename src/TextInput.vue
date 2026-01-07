<template>
  <form>
    <input
      id="test-me"
      v-model="input"
      autocomplete="on"
      name="test-me"
    >
  </form>
</template>

<script setup lang="ts">
import { useVModel } from '@vueuse/core';

const props = withDefaults(defineProps<{
  modelValue: string;
}>(), {
  modelValue: '',
});
const $emit = defineEmits<{
  (event: 'update:modelValue', payload: string): void
}>();
const input = useVModel(props, 'modelValue', $emit);
</script>
