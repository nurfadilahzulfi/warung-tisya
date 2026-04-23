<template>
  <TheNavbar
    :scrolled="scrolled"
    @open-mobile="mobileOpen = true"
  />

  <MobileMenu :open="mobileOpen" @close="mobileOpen = false" />

  <HeroSection />
  <FeaturesSection :features="features" />
  <MenuSection :menu="menu" :categories="categories" />
  <PromoSection />
  <TestimonialsSection :testimonials="testimonials" />
  <TheFooter />
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

import TheNavbar           from './components/TheNavbar.vue'
import MobileMenu          from './components/MobileMenu.vue'
import HeroSection         from './components/HeroSection.vue'
import FeaturesSection     from './components/FeaturesSection.vue'
import MenuSection         from './components/MenuSection.vue'
import PromoSection        from './components/PromoSection.vue'
import TestimonialsSection from './components/TestimonialsSection.vue'
import TheFooter           from './components/TheFooter.vue'

import { menuItems, features, testimonials, categories } from './data.js'

const scrolled   = ref(false)
const mobileOpen = ref(false)
const menu       = menuItems

function handleScroll() {
  scrolled.value = window.scrollY > 40
}

onMounted(()   => window.addEventListener('scroll', handleScroll))
onUnmounted(() => window.removeEventListener('scroll', handleScroll))
</script>