<template>
  <div class="hello">
    <h2>{{ msg }}</h2>
    <p>这是一个由 Vite 创建的 Vue 3 项目。</p>
  </div>
</template>

<script>
export default {
  name: 'HelloWorld',
  props: {
    msg: { type: String, required: true }
  }
}
</script>
