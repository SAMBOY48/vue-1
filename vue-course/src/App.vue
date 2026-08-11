<script setup>
import { ref } from "vue";
import { Menu, X } from "lucide-vue-next";

const pages = ref([
  { name: "Home", href: "#" },
  { name: "Service", href: "#service" },
  { name: "About", href: "#about" },
  { name: "Contact", href: "#contact" },
]);

const activePage = ref("#");
const open = ref(false);
</script>

<template>
  <!-- <Menu /> -->
  <!-- <X /> -->
  <div class="">
    <nav class="w-full px-5 py-4 shadow-md relative">
      <Menu class="md:hidden cursor-pointer" @click="open=true" />
      <ul
        class="w-1/2 md:flex gap-20 justify-center items-center mx-auto hidden"
      >
        <li
          v-for="(page, index) in pages"
          :key="index"
          class="text-lg font-semibold text-gray-500 hover:text-gray-900 transition duration-300"
          :class="
            activePage === page.href
              ? 'text-gray-900 border-b-4 border-blue-400 rounded-sm'
              : ''
          "
        >
          <a :href="page.href" @click="activePage = page.href">{{
            page.name
          }}</a>
        </li>
      </ul>

      <div
      v-show="open"
        class="layer bg-black/20 z-10 w-screen h-screen absolute top-0 left-0 md:hidden"
        
      ></div>

      <div v-show="open" 
        class="animation w-96 h-screen absolute top-0 left-0 z-20 bg-gray-100 px-5 py-3 md:hidden "
      >
        <div  class="w-full flex items-center justify-between">
          <h1 class="text-lg font-black">
            MY <span class="text-blue-500">NAV</span>
          </h1>
          <X :size="34" @click="open=false" class="cursor-pointer"/>
        </div>
        <div class=""></div>
      </div>
    </nav>
  </div>
</template>

<style scoped>
  .animation {
    animation: slider 1s ease;
  }

  @keyframes slider {
    from {
      transform: translatex(-100%);

    }

    to {
      transform: translatex(0%);
    }
    
  }
</style>
