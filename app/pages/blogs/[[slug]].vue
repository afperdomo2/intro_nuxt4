<template>
  <NavBar />

  <h1>Blogs</h1>

  <p>
    Es una ruta dinámica que captura todos los segmentos de la URL después de
    /blogs/.
  </p>
  <pre>
Por ejemplo:
/blogs/a → slug = ['a']
  </pre>

  <h2>Blog: {{ slug }}</h2>
  <h2>Blog: {{ $route.params.slug }}</h2>
</template>

<script setup lang="ts">
import { useRoute } from "vue-router";

const route = useRoute();
const slug = route.params.slug;
</script>
