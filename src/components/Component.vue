<script setup>
import { defineProps, ref } from 'vue';
defineProps(['name','age'])

</script>

<template>
    <div>
        <h1> Hello {{name}} your age is {{age}}</h1>
    </div>
</template>