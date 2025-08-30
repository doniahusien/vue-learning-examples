<script setup>
import Counter from "./components/Counter.vue";
import BasicForm from "./components/BasicForm.vue";
import ImageSrc from "./components/ImageSrc.vue";
import Summ from "./components/Summ.vue";
import Conditional from "./components/Conditional.vue";
import Watchers from "./components/Watchers.vue";
import TemplateRefs from "./components/TemplateRefs.vue";
import NamedSolt from "./components/NamedSolt.vue";
import { ref } from "vue";
import Component from "./components/Component.vue";
import DefSolt from "./components/DefSolt.vue";
import Emitting from "./components/Emitting.vue";
import Home from "./components/Home.vue";
import About from "./components/About.vue";
const tabs = { Home, About };
const currrentTab = ref("Home");
const childRef = ref(null);
const name = ref("");
const age = ref(0);
const handle = () => {
  childRef.value.sayHello();
};
const handleEmitted = (data) => {
  console.log(data);
};
</script>
<template>
  <!--  <TemplateRefs ref="childRef"/>
  <button @click="handle">CLik</button> -->

  <!--  
  <DefSolt>Default Slot</DefSolt>
  <NamedSolt>
  <template #header> <h1>From Header</h1></template>
  <template #body> <h1>From Body</h1></template>
  <template #Footer> <h1>From Footer</h1></template>
  </NamedSolt>
  -->
  <!-- 
  <input type="text" v-model="name" name="" id="">
  <input type="number" v-model="age" name="" id="">
  <Component name="John" age="30" />
  <Component :name="name" :age="age" />
  -->
  <!-- <Emitting @name="handleEmitted" /> -->

<button @click="currrentTab='Home'">Home </button>
<button @click="currrentTab='About'">About </button>
<KeepAlive>
  <component :is="tabs[currrentTab]" />

</KeepAlive>
</template>
