<template>
  <div>
    <h2>首页</h2>
    <HelloWorld msg="欢迎使用 Vite + Vue 3 + TypeScript" />
  </div>
</template>

<script lang="ts">
import HelloWorld from '../components/HelloWorld.vue'
export default {
  name: 'Home',
  components: { HelloWorld }
}
</script>
