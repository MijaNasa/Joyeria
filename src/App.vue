<template>
  <div class="app-wrapper">
    <AppNavbar />
    
    <main>
      <HeroSection />
      <AboutUs />
      <FeaturedCollection id="coleccion" />
      <CategoriesSection />
      <FeaturedProducts />
      <GallerySection />
      <TestimonialsSection />
      <ContactSection id="contacto" />
    </main>

    <FloatingWhatsApp />
    <AppFooter />
  </div>
</template>

<script setup>
import { onMounted } from 'vue';
import AppNavbar from './components/AppNavbar.vue';
import HeroSection from './components/HeroSection.vue';
import AboutUs from './components/AboutUs.vue';
import FeaturedCollection from './components/FeaturedCollection.vue';
import CategoriesSection from './components/CategoriesSection.vue';
import FeaturedProducts from './components/FeaturedProducts.vue';
import GallerySection from './components/GallerySection.vue';
import TestimonialsSection from './components/TestimonialsSection.vue';
import ContactSection from './components/ContactSection.vue';
import AppFooter from './components/AppFooter.vue';
import FloatingWhatsApp from './components/FloatingWhatsApp.vue';

onMounted(() => {
  const observerOptions = {
    threshold: 0.1
  };

  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('aos-animate');
      }
    });
  }, observerOptions);

  document.querySelectorAll('[data-aos]').forEach(el => observer.observe(el));
});
</script>

<style>
.app-wrapper {
  background-color: var(--primary-black);
  min-height: 100vh;
}

section {
  overflow: hidden;
}
</style>
