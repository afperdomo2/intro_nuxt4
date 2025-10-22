<template>
  <NavBar />

  <h1>Posts</h1>

  <p>
    Es una ruta dinámica que captura todos los segmentos de la URL después de
    /posts/.
  </p>
  <pre>
Por ejemplo:
/posts/a → slug = ['a']
/posts/a/b/c → slug = ['a', 'b', 'c']
  </pre>

  <h2>Post: {{ slug }}</h2>
  <h2>Post: {{ $route.params.slug }}</h2>
</template>

<script setup lang="ts">
import { useRoute } from "vue-router";

const route = useRoute();
const slug = route.params.slug;
</script>
