<script setup>
import Lenis from 'lenis'

onMounted(()=>{

  const lenis = new Lenis({
    autoRaf: true,
  })
  lenis.on('scroll', (e) => {})
})

</script>

<template>
  <nuxt-page/>
</template>
