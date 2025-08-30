<script setup>
import { reactive } from "vue";
const data = reactive({ name: "", age: null });
const greeting = () => {
  alert(`Hello, ${data.name}. You are ${data.age} years old.`);
};
</script>

<template>
  <form
    action=""
    @submit.prevent="greeting"
    class="flex flex-col gap-4 justify-center items-center min-h-screen"
  >
    <input
      type="text"
      name=""
      id=""
      v-model="data.name"
      placeholder="Enter Name"
      class="border-2 rounded-2xl p-2 w-1/4"
    />
    <input
      type="number"
      name=""
      id=""
      v-model="data.age"
      placeholder="Enter Age"
      class="border-2 rounded-2xl p-2 w-1/4"
    />
    <button
      type="submit"
      class="bg-amber-600 p-2 rounded-lg hover:bg-amber-500 hover:cursor-pointer text-white w-1/4"
    >
      Submit
    </button>
  </form>
</template>
