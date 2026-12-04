<script setup>
const props = defineProps({
  error: {
    type: Object,
    default: () => ({ statusCode: 404 }),
  },
})

const is404 = computed(() => props.error?.statusCode === 404)
const statusCode = computed(() => props.error?.statusCode || 500)

useHead({
  title: is404.value ? '404 | Paolo Miguel Pugeda' : 'Error | Paolo Miguel Pugeda',
})

function goHome() {
  clearError({ redirect: '/' })
}
</script>

<template>
  <div class="min-h-screen">
    <header>
      <NuxtLink to="/"><p>PMP</p></NuxtLink>
      <div class="nav">
        <NuxtLink to="/about"><p>About</p></NuxtLink>
        <NuxtLink to="/techStack"><p>Tech Stack</p></NuxtLink>
        <NuxtLink to="/certifications"><p>Certifications</p></NuxtLink>
      </div>
    </header>

    <main
      class="mx-auto flex min-h-[calc(100vh-70px)] max-w-3xl items-center justify-center px-6 py-16 text-center"
    >
      <section
        class="w-full rounded-[20px] border-2 border-[rgb(91,87,87)] bg-[rgb(52,52,54)] px-6 py-12 shadow-[1px_1px_6px_rgb(18,18,18)] sm:px-12"
      >
        <p
          class="text-[84px] font-black leading-none text-white/20 sm:text-[120px]"
          aria-hidden="true"
        >
          {{ statusCode }}
        </p>

        <template v-if="is404">
          <h1 class="mt-4 text-3xl font-bold text-[#F0F8FF] sm:text-5xl">
            Page not found
          </h1>
          <p class="mx-auto mt-5 max-w-xl text-base leading-relaxed text-white/80 sm:text-xl">
            The page you are looking for does not exist or may have been moved.
          </p>
        </template>

        <template v-else>
          <h1 class="mt-4 text-3xl font-bold text-[#F0F8FF] sm:text-5xl">
            Something went wrong
          </h1>
          <p class="mx-auto mt-5 max-w-xl text-base leading-relaxed text-white/80 sm:text-xl">
            An unexpected error occurred. Please return home and try again.
          </p>
        </template>

        <button
          type="button"
          class="mt-8 cursor-pointer rounded-md border-2 border-white bg-transparent px-6 py-3 font-bold text-white transition hover:bg-white hover:text-[rgb(52,52,54)]"
          @click="goHome"
        >
          Go back home
        </button>
      </section>
    </main>
  </div>
</template>
