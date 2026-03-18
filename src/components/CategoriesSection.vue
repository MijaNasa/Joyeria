<template>
  <section class="categories section-padding">
    <div class="container text-center">
      <div class="section-header" data-aos>
        <span class="subtitle gold-text">Explorá</span>
        <h2 class="serif">Nuestras Categorías</h2>
      </div>

      <div class="categories-grid">
        <div v-for="cat in categories" :key="cat.name" class="category-card" data-aos>
          <div class="cat-image">
            <img :src="cat.image" :alt="cat.name">
            <div class="cat-overlay">
              <h3 class="serif">{{ cat.name }}</h3>
              <a href="#contacto" class="cat-link">Ver más</a>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import imgAnillos from '../assets/images/anillos.png';
import imgCollares from '../assets/images/collares.png';
import imgPulseras from '../assets/images/pulseras.png';

const categories = [
  { name: 'Anillos', image: imgAnillos },
  { name: 'Collares', image: imgCollares },
  { name: 'Pulseras', image: imgPulseras },
];
</script>

<style scoped>
.text-center {
  text-align: center;
}

.section-header {
  margin-bottom: 4rem;
}

.subtitle {
  text-transform: uppercase;
  letter-spacing: 0.2em;
  font-size: 0.9rem;
  font-weight: 600;
  margin-bottom: 1rem;
  display: block;
}

h2 {
  font-size: 3rem;
  color: var(--pure-white);
}

.categories-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 2rem;
}

.category-card {
  position: relative;
  overflow: hidden;
  height: 500px;
}

.cat-image {
  width: 100%;
  height: 100%;
}

.cat-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.8s ease;
}

.category-card:hover img {
  transform: scale(1.1);
}

.cat-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(to top, rgba(10, 10, 10, 0.8), transparent);
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
  padding: 2.5rem;
  text-align: left;
}

.cat-overlay h3 {
  font-size: 2rem;
  color: var(--pure-white);
  margin-bottom: 1rem;
}

.cat-link {
  color: var(--gold-accent);
  text-transform: uppercase;
  font-size: 0.8rem;
  font-weight: 600;
  letter-spacing: 0.1em;
}

.cat-link::after {
  content: ' →';
}

@media (max-width: 992px) {
  .categories-grid {
    grid-template-columns: 1fr;
    gap: 1.5rem;
  }
  
  .category-card {
    height: 400px;
  }
}
</style>
