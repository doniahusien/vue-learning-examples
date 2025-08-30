<script setup>
import { computed, ref } from "vue";
const numOne = ref(0);
const numTwo = ref(0);
const sum = computed(() => numOne.value + numTwo.value);
</script>
<template>
  <div class="flex flex-col gap-4 justify-center items-center min-h-screen">
    <h2>Sum</h2>
    <div class="flex gap-4 justify-center items-center flex-col">
      <input type="number" v-model.lazy="numOne" class="w-1/2 border-b-2" />
      <input type="number" name="" id="" v-model.lazy="numTwo" class="w-1/2 border-b-2" />
    </div>
    <div>Sum: {{ sum }}</div>
  </div>
</template>
