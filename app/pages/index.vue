<template>
  <div>
    <h1>Главная страница</h1>

    <p>
      Этот сайт работает на Nuxt с серверным рендерингом (SSR).
    </p>

    <button @click="count++">
      Кликов: {{ count }}
    </button>
  </div>
</template>

<script setup>
const count = ref(0)

useSeoMeta({
  title: 'Главная — Мой первый Nuxt сайт',
  description: 'Изучаем мета-фреймворк Nuxt на практике'
})
</script>