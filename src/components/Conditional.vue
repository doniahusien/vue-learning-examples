<script setup >
import { reactive, ref } from "vue";
const isVisible = ref(true);
const isShown = ref(false);
const items=reactive([
  {id:1,name:5},
  {id:2,name:10},
  {id:3,name:200},
])
</script>
<template>
  <div>
    <p v-if="isVisible">Pragraph is shown now</p>
    <button @click="isVisible = !isVisible">Toggle paragraph</button>
  </div>
  <div>
    <p v-show="isShown">Pragraph show is shown </p>
    <button @click="isShown = !isShown">Toggle paragraph2</button>
  </div>
  <div>
  <ul v-for="item in items">
    <li :key="item.id" v-if="item.name>9 "> {{ item.name }}</li>
  </ul>
  </div>
</template>
