<script setup>
import { ref } from "vue";
const counter = ref(0);
const increment = () => {
  counter.value++;
};
const decrement = () => {
  if (counter.value === 0) return;
  counter.value--;
};
</script>

<template>
  <div class="flex flex-col items-center justify-center min-h-screen bg-gray-100">
    <h1 class="text-2xl text-blue-500">{{ counter }}</h1>
    <div class="space-x-4 mt-4">
      <button
        @click="increment"
        class="border-2 p-2 rounded-2xl bg-blue-500 text-white hover:bg-blue-700 hover:cursor-pointer"
      >
        Increment
      </button>
      <button
        @click="decrement"
        class="border-2 p-2 rounded-2xl bg-blue-500 text-white hover:bg-blue-700 hover:cursor-pointer"
      >
        Decrement
      </button>
    </div>
  </div>
</template>
