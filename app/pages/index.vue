<script setup>
// alle Pages laden (Dateien + Pfad)
const pages = import.meta.glob('/pages/**/*.vue', { eager: true })

// aus den Dateipfaden echte Routen bauen
const links = Object.keys(pages)
  .map((file) => {
    return file
      .replace('/pages', '')
      .replace('.vue', '')
      .replace(/\/index$/, '') || '/'
  })
  .filter((route) => route !== '/') // optional: index rausfiltern
</script>

<template>
  <div>
    In diesem Project sind die ganzen Mockups für mein Portfolio
  </div>
  <a v-for="link in links" :href="link">{{ link }}</a>
</template>