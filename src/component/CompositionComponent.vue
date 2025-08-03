<script setup>
const name = 'hanif'

const showName = () => console.log(name)
</script>

<template>
  <h1>{{ name }}</h1>
  <button @click="showName">show name in composition component</button>
</template>
