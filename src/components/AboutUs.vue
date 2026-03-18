<template>
  <section class="about section-padding">
    <div class="container about-grid">
      <div class="about-image" data-aos>
        <div class="image-wrapper">
          <img src="../assets/images/about.png" alt="Artesanía Joyería Aura">
          <div class="image-border"></div>
        </div>
      </div>
      
      <div class="about-content" data-aos>
        <span class="subtitle gold-text">Nuestra Esencia</span>
        <h2 class="serif">Compromiso con la Excelencia</h2>
        <p>En <strong>Joyería Aura</strong>, ubicada en el corazón de Rosario, transformamos metales nobles y piedras preciosas en tesoros que cuentan historias. Nuestra pasión por el detalle y el diseño exclusivo nos define.</p>
        <p>Cada pieza es seleccionada y trabajada bajo los más altos estándares de calidad, garantizando durabilidad y un brillo inigualable que trasciende el tiempo.</p>
        
        <div class="v-stats">
          <div class="stat-item">
            <span class="serif stat-number">+10</span>
            <span class="stat-label">Años de Trayectoria</span>
          </div>
          <div class="stat-item">
            <span class="serif stat-number">100%</span>
            <span class="stat-label">Calidad Garantizada</span>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.about-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 5rem;
  align-items: center;
}

.about-image {
  position: relative;
}

.image-wrapper {
  position: relative;
  z-index: 2;
}

img {
  width: 100%;
  height: auto;
  display: block;
}

.image-border {
  position: absolute;
  top: 2rem;
  left: -2rem;
  width: 100%;
  height: 100%;
  border: 1px solid var(--gold-accent);
  z-index: -1;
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
  margin-bottom: 2rem;
  color: var(--pure-white);
}

p {
  color: var(--text-secondary);
  margin-bottom: 1.5rem;
  font-size: 1.1rem;
}

.v-stats {
  display: flex;
  gap: 3rem;
  margin-top: 3rem;
  padding-top: 2rem;
  border-top: 1px solid rgba(255, 255, 255, 0.1);
}

.stat-number {
  display: block;
  font-size: 2rem;
  color: var(--gold-accent);
}

.stat-label {
  font-size: 0.8rem;
  text-transform: uppercase;
  color: var(--text-muted);
  letter-spacing: 0.1em;
}

@media (max-width: 992px) {
  .about-grid {
    grid-template-columns: 1fr;
    gap: 4rem;
  }
  
  .about-image {
    order: 2;
  }
}
</style>
