<script setup>
const url = useRequestURL()


const title = 'About | Paolo Miguel Pugeda'
const description = 'Learn more about Paolo Miguel Pugeda'


useHead({
  title,
  link: [{ rel: 'canonical', href: url.href }],
})


useSeoMeta({
  description,
  ogTitle: title,
  ogDescription: description,
  ogType: 'website',
  ogUrl: url.href,
  ogImage: `${url.origin}/images/profile-pic.png`,
  ogImageAlt: 'Picture of Paolo Miguel Pugeda',
})
</script> 

<template>
  <main class="flex min-h-[calc(100vh-70px)] flex-col items-center justify-center gap-8 px-4 py-12">
    <h1 class="text-center text-[50px] [text-shadow:_1px_2px_20px_rgba(0,0,0,0.8)]">
      About
    </h1>

    <div class="aura aura-silver w-full max-w-3xl">
      <article class="card w-full overflow-hidden border-2 border-[rgb(91,87,87)] bg-[rgb(75,72,72)] shadow-sm">
        <div class="card-body gap-5 p-5 text-justify text-base leading-relaxed sm:p-8 sm:text-lg md:text-xl">
          <p>
            I’m passionate about technology and curious about how software shapes everyday experiences. I enjoy playing video games, which sparked my interest
            in how applications and systems are built behind the scenes. Exploring code, experimenting with designs, and learning new tools have become hobbies
            that continuously push me to improve my skills. I like solving problems and finding creative ways to turn ideas into working solutions. Every
            project I work on is an opportunity to grow and better understand the world of development.
          </p>

          <p>
            Professionally, I aspire to become a software developer and eventually a software engineer who builds reliable, efficient, and user-friendly
            applications. I hope to work on projects that challenge me while allowing me to contribute meaningful solutions. My goal is to keep learning,
            improving, and creating software that makes a positive impact.
          </p>
        </div>
      </article>
    </div>
  </main>
</template>