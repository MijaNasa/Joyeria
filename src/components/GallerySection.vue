<template>
  <section class="gallery section-padding">
    <div class="container full-width">
      <div class="section-header text-center" data-aos>
        <span class="subtitle gold-text">Inspiración</span>
        <h2 class="serif">Galería de Estilo</h2>
      </div>

      <div class="gallery-grid">
        <div v-for="(img, idx) in galleryImages" :key="idx" class="gallery-item" data-aos>
          <img :src="img" alt="Inspiración Aura">
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import imgG1 from '../assets/images/g1.png';
import imgH1 from '../assets/images/hero.png';
import imgA1 from '../assets/images/about.png';
import imgF2 from '../assets/images/f2.png';

const galleryImages = [imgG1, imgH1, imgA1, imgF2];
</script>

<style scoped>
.text-center { text-align: center; }
.section-header { margin-bottom: 4rem; }

.gallery-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 1rem;
}

.gallery-item {
  height: 400px;
  overflow: hidden;
}

.gallery-item img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 1.2s ease;
}

.gallery-item:hover img {
  transform: scale(1.1);
}

@media (max-width: 992px) {
  .gallery-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 576px) {
  .gallery-grid {
    grid-template-columns: 1fr;
  }
}
</style>
