<script setup>
import { ref } from 'vue'

const menuOpen = ref(false)
</script>

<template>
  <header>
    <NuxtLink to="/" @click="menuOpen = false"><p>PMP</p></NuxtLink>

    <div class="nav">
      <NuxtLink to="/about"><p>About</p></NuxtLink>
      <NuxtLink to="/techStack"><p>Tech Stack</p></NuxtLink>
      <NuxtLink to="/certifications"><p>Certifications</p></NuxtLink>
    </div>

    <button
      id="burger"
      type="button"
      class="hidden text-[30px] text-[#F0F8FF]"
      :aria-expanded="menuOpen"
      aria-controls="menu"
      aria-label="Toggle navigation menu"
      @click="menuOpen = !menuOpen"
    >
      ☰
    </button>
  </header>

  <nav class="relative">
    <div
      id="menu"
      v-show="menuOpen"
      class="fixed left-0 top-[70px] pb-[20px] pt-[20px] w-full z-50 bg-[rgb(17,17,18)] border-y border-black flex justify-center items-end"
    >
      <div class="text-xl flex flex-col gap-12 items-center">
        <NuxtLink to="/about" @click="menuOpen = false"><p>About</p></NuxtLink>
        <NuxtLink to="/techStack" @click="menuOpen = false"><p>Tech Stack</p></NuxtLink>
        <NuxtLink to="/certifications" @click="menuOpen = false"><p>Certifications</p></NuxtLink>
      </div>
    </div>
  </nav>
</template>
