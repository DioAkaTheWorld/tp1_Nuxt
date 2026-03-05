<template>
  <div class="app-container">
    <header class="navbar">
      <nav>
        <NuxtLink to="/">Accueil</NuxtLink>
        <NuxtLink to="/bonjour">Page Bonjour</NuxtLink>
        <NuxtLink to="/salut">Page Salut</NuxtLink>
      </nav>
    </header>
    <img src="/assets/logo.jpg" alt="Logo">
    <main class="content">
      <NuxtPage />
    </main>
  </div>
</template>
<script setup lang="ts">
</script>

<style scoped>
.app-container img {
max-width: 200px;
margin: 20px auto;
}
</style>