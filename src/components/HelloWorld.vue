<script setup lang="ts">
defineProps<{
  msg: string
}>()
</script>

<template>
  <div>
    <h2>{{ msg }}</h2>
    <p>This is a reusable component that can be used in multiple places.</p>
  </div>
</template>

<style scoped>
h2 {
  color: #42b883;
}
</style>