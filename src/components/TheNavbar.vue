<template>
  <nav class="navbar" :class="{ scrolled }">
    <a class="nav-logo" href="#">
      <span class="logo-dot"></span>Warung Tisya
    </a>

    <ul class="nav-links">
      <li><a href="#menu">Menu</a></li>
      <li><a href="#promo">Promo</a></li>
      <li><a href="#tentang">Tentang</a></li>
      <li><a href="#kontak">Kontak</a></li>
    </ul>

    <div class="hamburger" @click="$emit('open-mobile')"
      <span></span>
      <span></span>
      <span></span>
    </div>
  </nav>
</template>

<script setup>
defineProps({ scrolled: Boolean })
defineEmits(['open-mobile'])
</script>

<style scoped>
.navbar {
  position: fixed;
  top: 0; left: 0; right: 0;
  z-index: 100;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 14px 5vw;
  background: rgba(253, 246, 237, 0.88);
  backdrop-filter: blur(14px);
  border-bottom: 1px solid rgba(164, 96, 42, 0.15);
  transition: box-shadow 0.3s;
}

.navbar.scrolled {
  box-shadow: 0 4px 24px var(--shadow);
}

.nav-logo {
  font-family: 'Playfair Display', serif;
  font-size: 1.5rem;
  font-weight: 700;
  color: var(--brown-deep);
  text-decoration: none;
  display: flex;
  align-items: center;
  gap: 8px;
}

.logo-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: var(--amber);
  display: inline-block;
}

.nav-links {
  display: flex;
  gap: 28px;
  list-style: none;
}

.nav-links a {
  text-decoration: none;
  font-size: 0.9rem;
  font-weight: 500;
  color: var(--brown-mid);
  transition: color 0.2s;
}

.nav-links a:hover {
  color: var(--amber);
}


.hamburger {
  display: none;
  flex-direction: column;
  gap: 5px;
  cursor: pointer;
}

.hamburger span {
  display: block;
  width: 24px;
  height: 2px;
  background: var(--brown-deep);
  border-radius: 2px;
  transition: 0.3s;
}

@media (max-width: 900px) {
  .nav-links {
    display: none;
  }
  .hamburger {
    display: flex;
  }
}
</style>