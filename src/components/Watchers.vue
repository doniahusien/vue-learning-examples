<script setup>
import { ref, watch } from "vue";
const num = ref(0);
watch(num, (newVal,oldVal) => {
    console.log(`New value: ${newVal}, Old value: ${oldVal}`);
    fetch("https://jsonplaceholder.typicode.com/todos/1")
},{immediate:true})
</script>

<template>
    <div>
        <input type="text" v-model.number="num">
    </div>
</template>