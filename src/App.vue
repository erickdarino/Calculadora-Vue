<script setup>
  import { ref, computed } from 'vue'
    import Calculadora from './Calculadora.vue'
</script>

<template>
  <div class="container mx-auto bg-secondary m-5 p-5 rounded">
    <div class="row justify-content-center">
      <h1 class="text-center fs-1 fw-bolder text-light">Calculadora Vue</h1>
      <Calculadora />
    </div>
  </div>
</template>

<style scoped>
</style>
