<script setup lang="ts">
const apiUrl = import.meta.env.VITE_API_URL;

fetch(`${apiUrl}/api/hello`)
  .then(res => res.json())
  .then(data => console.log("Respuesta del backend:", data))
  .catch(err => console.error("Error conectando al backend:", err));
</script>

<template>
  <h1>Mi Frontend con Vue + Vite</h1>
  <p>Revisa la consola del navegador para ver la respuesta del backend.</p>
</template>

