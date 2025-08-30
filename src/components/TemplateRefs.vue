<script setup>
import { onMounted, ref } from "vue";
const inputRef = ref("null")
onMounted(() => {
    inputRef.value.focus();
})  
const sayHello = () => {
    alert("Hello")
}
defineExpose({ sayHello });
</script>

<template>
    <input ref="inputRef" type="text"  />
    <button @click="focusing">Focus</button>
</template>