<script setup>
import UserProvider from '../components/UserProvider.vue'
</script>

<template>
  <div>
    <h1>UserProvider</h1>
    <UserProvider>
      <template #default="{ users }">
        <ul>
          <li v-for="user in users" :key="user.id">
            {{ user.name }} - {{ user.email }}
          </li>
        </ul>
      </template>
    </UserProvider>
  </div>
</template>

<style scoped>

</style>
