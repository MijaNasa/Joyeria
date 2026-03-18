<template>
  <section class="collection section-padding" id="coleccion">
    <div class="container">
      <div class="section-header text-center" data-aos>
        <span class="subtitle gold-text">Elegancia Única</span>
        <h2 class="serif">Colección Destacada</h2>
      </div>

      <div class="collection-grid">
        <div v-for="product in collectionProducts" :key="product.id" class="product-card" data-aos>
          <div class="product-image">
            <img :src="product.image" :alt="product.name">
            <div class="product-overlay">
              <a href="https://wa.me/543410000000" class="btn-primary">Consultar</a>
            </div>
          </div>
          <div class="product-info">
            <h3 class="serif">{{ product.name }}</h3>
            <p>{{ product.description }}</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import imgF1 from '../assets/images/f1.png';
import imgF2 from '../assets/images/f2.png';
import imgF3 from '../assets/images/f3.png';

const collectionProducts = [
  { id: 1, name: 'Anillo Eterno White', description: 'Oro blanco de 18k con diamante central de talla brillante.', image: imgF1 },
  { id: 2, name: 'Aros Textura Gold', description: 'Diseño exclusivo con texturas orgánicas en oro amarillo.', image: imgF2 },
  { id: 3, name: 'Pulsera Esmeralda', description: 'Brazalete delicado con esmeraldas naturales seleccionadas.', image: imgF3 },
];
</script>

<style scoped>
.text-center { text-align: center; }
.section-header { margin-bottom: 4rem; }

.collection-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 3rem;
}

.product-card {
  transition: transform 0.4s ease;
}

.product-image {
  position: relative;
  overflow: hidden;
  margin-bottom: 1.5rem;
  aspect-ratio: 1/1;
  background: #111;
}

.product-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.8s ease;
}

.product-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(10, 10, 10, 0.4);
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transition: opacity 0.4s ease;
}

.product-card:hover .product-overlay { opacity: 1; }
.product-card:hover img { transform: scale(1.05); }

.product-info h3 {
  font-size: 1.4rem;
  color: var(--pure-white);
  margin-bottom: 0.5rem;
}

.product-info p {
  color: var(--text-muted);
  font-size: 0.9rem;
}

@media (max-width: 992px) {
  .collection-grid {
    grid-template-columns: 1fr;
    gap: 3rem;
  }
}
</style>
