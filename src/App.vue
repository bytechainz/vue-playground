<script setup>
import CompositionComponent from './component/CompositionComponent.vue'
import MainButton from './component/MainButton.vue'
import OptionsComponent from './component/OptionsComponent.vue'
const name = 'tama'
</script>

<template>
  <MainButton />
  <p>{{ name }}</p>
  <h1>You did it!</h1>
  <OptionsComponent />
  <CompositionComponent />
</template>

<style scoped></style>
