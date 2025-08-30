<script setup>
import { ref } from "vue";
const srcImg = ref("https://pixabay.com/photos/dog-puppy-husky-fur-animals-7785066.jpg");
const changeImg = () => {
  srcImg.value = "https://pixabay.com/photos/snow-leaves-fall-forest-floor-8433815/";
};
</script>

<template>
  <div class="flex flex-col items-center justify-center min-h-screen gap-4">
    <img :src="srcImg" alt="" />
    <button @click="changeImg" class="hover:cursor-pointer">Change Image</button>
  </div>
</template>
