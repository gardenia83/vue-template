<template>
  <div class="app">
    <div class="wrapper">
      <a href="https://v3.vuejs.org/" target="_blank">
        <img alt="Vue logo" src="@/assets/logo.svg" />
      </a>
      <h1>{{ message }}</h1>
      <button @click="handleClick">修改文案</button>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";
const message = ref("Hello Vue with Webpack");
const handleClick = () => {
  message.value = "Hello World";
};
</script>
<style scoped>
.app {
  background-image: url("~@/assets/bg.jpeg");
  height: 100%;
}
.wrapper {
  display: flex;
  align-items: center;
}
.wrapper > a {
  display: inline-flex;
  align-items: center;
  margin-right: 0.5rem;
  line-height: 1.5rem;
}
.wrapper > a > img {
  width: 1.5rem;
  height: 1.5rem;
}
h1 {
  color: #42b983;
  font-size: 1.5rem;
  margin: 0;
}
</style>
