<script setup lang="ts">
  import MagicKeys from './MagicKeys.vue';
  import TextInput from './TextInput.vue';
  import { ref } from 'vue';

  const textValue = ref('');
</script>

<template>
  <MagicKeys />

  <TextInput v-model="textValue" />
</template>

<style scoped></style>
