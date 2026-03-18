<template>
  <section class="featured-products section-padding">
    <div class="container glass-container" data-aos>
      <div class="content">
        <h2 class="serif">Piezas Excepcionales</h2>
        <p>Seleccionadas para quienes buscan la excelencia en cada detalle.</p>
        <div class="products-mini">
          <div v-for="p in miniProducts" :key="p.name" class="mini-card">
            <span class="gold-text serif">#{{ p.rank }}</span>
            <h4 class="serif">{{ p.name }}</h4>
          </div>
        </div>
        <a href="https://wa.me/543410000000" class="btn-primary">Consultar Disponibilidad</a>
      </div>
    </div>
  </section>
</template>

<script setup>
const miniProducts = [
  { rank: '01', name: 'Alianza Oro Blanco' },
  { rank: '02', name: 'Collar Gota de Sol' },
  { rank: '03', name: 'Aros Glamour Diamond' }
];
</script>

<style scoped>
.glass-container {
  background: rgba(212, 175, 55, 0.05);
  padding: 6rem;
  border: 1px solid var(--border-gold);
  text-align: center;
}

h2 {
  font-size: 3.5rem;
  margin-bottom: 1.5rem;
}

p {
  color: var(--text-secondary);
  margin-bottom: 4rem;
  font-size: 1.2rem;
}

.products-mini {
  display: flex;
  justify-content: center;
  gap: 5rem;
  margin-bottom: 4rem;
}

.mini-card h4 {
  font-size: 1.2rem;
  margin-top: 0.5rem;
}

@media (max-width: 768px) {
  .glass-container {
    padding: 3rem 1.5rem;
  }
  
  .products-mini {
    flex-direction: column;
    gap: 2rem;
  }
}
</style>
