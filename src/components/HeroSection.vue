<template>
  <section class="hero">
    <div class="hero-image">
      <img src="../assets/images/hero.png" alt="Joyería de lujo">
      <div class="overlay"></div>
    </div>
    
    <div class="container hero-content">
      <div class="content-wrapper" data-aos>
        <h1 class="serif">Elegancia que trasciende</h1>
        <p>Descubrí piezas únicas que realzan tu estilo con exclusividad y distinción.</p>
        <div class="hero-btns">
          <a href="#coleccion" class="btn-primary">Ver colección</a>
          <a href="https://wa.me/543410000000" class="btn-secondary">Consultar WhatsApp</a>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.hero {
  position: relative;
  height: 100vh;
  width: 100%;
  display: flex;
  align-items: center;
  color: var(--pure-white);
}

.hero-image {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: -1;
}

.hero-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  filter: brightness(0.6);
}

.overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(to right, rgba(10, 10, 10, 0.8), transparent);
}

.hero-content {
  z-index: 10;
}

.content-wrapper {
  max-width: 650px;
}

h1 {
  font-size: clamp(3rem, 8vw, 5rem);
  line-height: 1.1;
  margin-bottom: 2rem;
  letter-spacing: -0.01em;
}

p {
  font-size: 1.2rem;
  font-weight: 300;
  margin-bottom: 3rem;
  color: rgba(255, 255, 255, 0.8);
  letter-spacing: 0.05em;
}

.hero-btns {
  display: flex;
  gap: 1.5rem;
  flex-wrap: wrap;
}

@media (max-width: 768px) {
  .hero {
    text-align: center;
    justify-content: center;
  }
  
  .overlay {
    background: radial-gradient(circle, transparent, rgba(10, 10, 10, 0.8));
  }

  .hero-btns {
    justify-content: center;
  }
}
</style>
