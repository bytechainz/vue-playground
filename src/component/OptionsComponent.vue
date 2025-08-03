<script>
export default {
  data() {
    return {
      name: 'tama',
    }
  },
  methods: {
    showName() {
      console.log(this.name)
    },
  },
}
</script>

<template>
  <h1>{{ name }}</h1>
  <button @click="showName">show name in options component</button>
</template>
