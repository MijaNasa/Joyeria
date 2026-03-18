<template>
  <nav :class="['navbar', { 'scrolled': isScrolled }]">
    <div class="container nav-content">
      <div class="logo">
        <h1 class="serif">JOYERÍA AURA</h1>
      </div>
      
      <div class="nav-links" :class="{ 'active': isMenuOpen }">
        <a href="#" @click="closeMenu">Inicio</a>
        <a href="#coleccion" @click="closeMenu">Colección</a>
        <a href="#contacto" @click="closeMenu">Contacto</a>
        <a href="https://wa.me/543410000000" class="nav-cta" @click="closeMenu">WhatsApp</a>
      </div>

      <button class="menu-toggle" @click="toggleMenu">
        <span :class="{ 'open': isMenuOpen }"></span>
        <span :class="{ 'open': isMenuOpen }"></span>
        <span :class="{ 'open': isMenuOpen }"></span>
      </button>
    </div>
  </nav>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue';

const isScrolled = ref(false);
const isMenuOpen = ref(false);

const handleScroll = () => {
  isScrolled.value = window.scrollY > 50;
};

const toggleMenu = () => {
  isMenuOpen.value = !isMenuOpen.value;
};

const closeMenu = () => {
  isMenuOpen.value = false;
};

onMounted(() => {
  window.addEventListener('scroll', handleScroll);
});

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll);
});
</script>

<style scoped>
.navbar {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  z-index: 1000;
  padding: 1.5rem 0;
  transition: var(--transition-smooth);
}

.navbar.scrolled {
  padding: 1rem 0;
  background: rgba(10, 10, 10, 0.95);
  backdrop-filter: blur(10px);
  border-bottom: 1px solid var(--border-gold);
}

.nav-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo h1 {
  font-size: 1.5rem;
  color: var(--gold-accent);
  margin: 0;
}

.nav-links {
  display: flex;
  gap: 2.5rem;
  align-items: center;
}

.nav-links a {
  font-size: 0.9rem;
  font-weight: 500;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  color: var(--pure-white);
}

.nav-links a:hover {
  color: var(--gold-accent);
}

.nav-cta {
  border: 1px solid var(--gold-accent);
  padding: 0.6rem 1.5rem;
  color: var(--gold-accent) !important;
}

.nav-cta:hover {
  background: var(--gold-accent);
  color: var(--primary-black) !important;
}

.menu-toggle {
  display: none;
  flex-direction: column;
  gap: 6px;
  width: 30px;
}

.menu-toggle span {
  display: block;
  width: 100%;
  height: 2px;
  background-color: var(--pure-white);
  transition: var(--transition-smooth);
}

.menu-toggle span.open:nth-child(1) {
  transform: translateY(8px) rotate(45deg);
}

.menu-toggle span.open:nth-child(2) {
  opacity: 0;
}

.menu-toggle span.open:nth-child(3) {
  transform: translateY(-8px) rotate(-45deg);
}

@media (max-width: 768px) {
  .menu-toggle {
    display: flex;
  }

  .nav-links {
    position: fixed;
    top: 0;
    right: -100%;
    width: 80%;
    height: 100vh;
    background: var(--primary-black);
    flex-direction: column;
    justify-content: center;
    transition: var(--transition-smooth);
    z-index: 999;
  }

  .nav-links.active {
    right: 0;
  }
}
</style>
