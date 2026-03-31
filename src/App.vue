<script setup>
import { RouterView, RouterLink } from 'vue-router'
</script>

<template>
  <nav>
    <RouterLink class="nav-link" to="/">Alert</RouterLink> |
    <RouterLink class="nav-link" to="/about">UserProvider</RouterLink>
  </nav>
  <RouterView />
</template>

<style scoped>
nav .nav-link {
  text-decoration: none;
  color: #42b983;
  font-weight: bold;
}
nav {
  margin-bottom: 1rem;
}
</style>
