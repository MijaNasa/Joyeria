<template>
  <footer class="footer">
    <div class="container footer-content">
      <div class="footer-brand">
        <h2 class="serif">JOYERÍA AURA</h2>
        <p>Elegancia que trasciende.</p>
      </div>

      <div class="footer-links">
        <div class="link-group">
          <h4 class="serif">Explorar</h4>
          <a href="#">Inicio</a>
          <a href="#coleccion">Colección</a>
          <a href="#contacto">Contacto</a>
        </div>
        <div class="link-group">
          <h4 class="serif">Seguinos</h4>
          <a href="#">Instagram</a>
          <a href="#">Facebook</a>
        </div>
      </div>

      <div class="footer-bottom">
        <p>&copy; 2026 Joyería Aura. Rosario, Argentina.</p>
        <p>Diseño exclusivo para vos.</p>
      </div>
    </div>
  </footer>
</template>

<style scoped>
.footer {
  padding: 6rem 0 3rem;
  background-color: #050505;
  border-top: 1px solid rgba(255, 255, 255, 0.05);
}

.footer-content {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: 4rem;
}

.footer-brand h2 {
  color: var(--gold-accent);
  font-size: 2rem;
  margin-bottom: 1rem;
}

.footer-brand p {
  color: var(--text-muted);
  letter-spacing: 0.1em;
  text-transform: uppercase;
  font-size: 0.8rem;
}

.footer-links {
  display: flex;
  gap: 4rem;
}

.link-group h4 {
  color: var(--pure-white);
  margin-bottom: 1.5rem;
  font-size: 1.1rem;
}

.link-group a {
  display: block;
  color: var(--text-muted);
  font-size: 0.9rem;
  margin-bottom: 0.8rem;
}

.link-group a:hover {
  color: var(--gold-accent);
}

.footer-bottom {
  grid-column: 1 / -1;
  padding-top: 3rem;
  margin-top: 3rem;
  border-top: 1px solid rgba(255, 255, 255, 0.05);
  display: flex;
  justify-content: space-between;
  color: var(--text-muted);
  font-size: 0.8rem;
}

@media (max-width: 768px) {
  .footer-content {
    grid-template-columns: 1fr;
  }
  
  .footer-links {
    flex-direction: column;
    gap: 2.5rem;
  }

  .footer-bottom {
    flex-direction: column;
    gap: 1rem;
    text-align: center;
  }
}
</style>
