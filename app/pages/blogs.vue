<!-- Este componente funciona como un wrapper para /app/pages/blogs (se llaman igual) -->
<template>
  <div>
    <h1 style="color: blueviolet">Esta es la página de blogs</h1>

    <NuxtPage />
  </div>
</template>

<script setup lang="ts">
definePageMeta({
  layout: "blogs",
});
</script>
