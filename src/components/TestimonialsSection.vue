<template>
  <section class="testimonials section-padding glass">
    <div class="container">
      <div class="section-header text-center" data-aos>
        <span class="subtitle gold-text">Experiencias</span>
        <h2 class="serif">Lo que dicen nuestros clientes</h2>
      </div>

      <div class="testimonials-grid">
        <div v-for="(t, idx) in testimonials" :key="idx" class="testimonial-card" data-aos>
          <div class="stars">★★★★★</div>
          <p class="quote">"{{ t.text }}"</p>
          <p class="author serif">{{ t.author }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const testimonials = [
  { text: 'La calidad de las piezas es excepcional. Compré un anillo de compromiso y superó todas mis expectativas.', author: 'Martina Rossi' },
  { text: 'Excelente atención personalizada por WhatsApp. Me ayudaron a elegir el regalo perfecto para mi aniversario.', author: 'Julián Gómez' },
  { text: 'Diseños únicos que no se encuentran en ningún otro lado en Rosario. Muy recomendados.', author: 'Sofía Martínez' }
];
</script>

<style scoped>
.text-center { text-align: center; }
.section-header { margin-bottom: 4rem; }

.testimonials-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 2rem;
}

.testimonial-card {
  padding: 3rem 2rem;
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid rgba(212, 175, 55, 0.1);
  text-align: center;
  transition: transform 0.4s ease;
}

.testimonial-card:hover {
  transform: translateY(-10px);
  border-color: var(--gold-accent);
}

.stars {
  color: var(--gold-accent);
  margin-bottom: 1.5rem;
  letter-spacing: 0.2em;
}

.quote {
  font-style: italic;
  color: var(--text-secondary);
  margin-bottom: 2rem;
  font-size: 1.1rem;
}

.author {
  color: var(--pure-white);
  font-size: 1.2rem;
  letter-spacing: 0.1em;
}

@media (max-width: 992px) {
  .testimonials-grid {
    grid-template-columns: 1fr;
  }
}
</style>
