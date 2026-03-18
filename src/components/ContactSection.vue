<template>
  <section class="contact section-padding" id="contacto">
    <div class="container contact-grid">
      <div class="contact-info" data-aos>
        <span class="subtitle gold-text">Contacto</span>
        <h2 class="serif">Estemos en contacto</h2>
        <p>¿Tenes alguna consulta o buscas una pieza en especial? Escribinos por WhatsApp o visitanos en nuestro Showroom.</p>
        
        <div class="info-items">
          <div class="info-item">
            <span class="label gold-text serif">Ubicación</span>
            <p>Rosario, Santa Fe, Argentina</p>
          </div>
          <div class="info-item">
            <span class="label gold-text serif">Teléfono</span>
            <p>+54 341 000-0000</p>
          </div>
          <div class="info-item">
            <span class="label gold-text serif">WhatsApp</span>
            <p>341-000-0000</p>
          </div>
        </div>

        <div class="contact-btns">
          <a href="https://wa.me/543410000000" class="whatsapp-btn">
            Consultar por WhatsApp
          </a>
        </div>
      </div>

      <div class="contact-cta glass" data-aos>
        <h2 class="serif">Encontrá la joya perfecta</h2>
        <p>Consultá disponibilidad y precios de nuestras piezas exclusivas de forma directa y personalizada.</p>
        <a href="https://wa.me/543410000000" class="btn-primary">Ver Colección completa</a>
      </div>
    </div>
  </section>
</template>

<style scoped>
.contact-grid {
  display: grid;
  grid-template-columns: 1.2fr 1fr;
  gap: 6rem;
  align-items: center;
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
  margin-bottom: 1.5rem;
}

p {
  color: var(--text-secondary);
  font-size: 1.1rem;
  margin-bottom: 3rem;
}

.info-items {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 2rem;
  margin-bottom: 3rem;
}

.label {
  display: block;
  text-transform: uppercase;
  font-size: 0.8rem;
  margin-bottom: 0.5rem;
  letter-spacing: 0.1em;
}

.contact-cta {
  padding: 4rem;
  text-align: center;
  border: 1px solid var(--border-gold);
}

.contact-cta h2 {
  font-size: 2.5rem;
  margin-bottom: 1.5rem;
}

@media (max-width: 992px) {
  .contact-grid {
    grid-template-columns: 1fr;
    gap: 4rem;
  }
}
</style>
