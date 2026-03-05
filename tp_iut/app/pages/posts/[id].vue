<script setup lang="ts">
const route = useRoute()
console.log("ID de l'article :", route.params.id)
</script>

<template>
  <div style="padding: 20px;">
    <h1 v-if="route.params.id === '1'">C’est l’heure du duel</h1>
    <h1 v-else-if="route.params.id === '2'">En avant Pikachu</h1>
    <h1 v-else>Article numéro {{ route.params.id }}</h1>

    <p>Contenu de l'article...</p>

    <div style="margin-top: 30px; padding-top: 10px; border-top: 1px solid #ccc;">
      <h3>Voir d'autres articles :</h3>
      <NuxtLink to="/posts/1" style="margin-right: 15px;">Aller au post 1</NuxtLink>
      <NuxtLink to="/posts/2" style="margin-right: 15px;">Aller au post 2</NuxtLink>
      <NuxtLink to="/posts/3">Aller au post 3</NuxtLink>
    </div>

    <div style="margin-top: 20px;">
      <NuxtLink to="/">Retour à l'accueil</NuxtLink>
    </div>
  </div>
</template>