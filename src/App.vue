<script setup lang="ts">
import GomokuBoard from './components/GomokuBoard.vue'
</script>

<template>
  <div class="app-container">
    <GomokuBoard />
  </div>
</template>

<style scoped>
.app-container {
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 20px;
}
</style>
