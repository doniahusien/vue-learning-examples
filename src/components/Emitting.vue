<script setup>
const emit = defineEmits(["name"]);
const handleName = () => {
    emit("name","donia");
}
</script>

<template>
<button @click="handleName"> Hello </button>
</template>