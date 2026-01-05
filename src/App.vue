<template>
  <div class="app-container">
    <Header />
    <Hero />
    <CarCards />
    <Footer />
  </div>
</template>

<script setup>
import Header from './components/Header.vue'
import Hero from './components/Hero.vue'
import CarCards from './components/CarCards.vue'
import Footer from './components/Footer.vue'
</script>

<style scoped>
.app-container {
  width: 100%;
  min-height: 100vh;
}
</style>

