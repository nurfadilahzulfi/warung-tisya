<template>
  <section class="hero">
    <div class="hero-bg"></div>

    <div class="hero-content">
      <div class="hero-badge">Warung Terpopuler 2024</div>
      <h1>Cita Rasa <em>Nusantara</em><br>yang Bikin Ketagihan</h1>
      <p>Nikmati sajian masakan rumahan khas Indonesia yang lezat, segar, dan dibuat dengan cinta. Dari meja dapur kami langsung ke meja makan Anda.</p>
      <div class="hero-actions">
        <a href="#menu" class="btn-primary">Lihat Menu</a>
        <a href="#tentang" class="btn-outline">Tentang Kami</a>
      </div>
      <div class="hero-stats">
        <div class="stat-item">
          <div class="stat-num">120+</div>
          <div class="stat-label">Menu pilihan</div>
        </div>
        <div class="stat-item">
          <div class="stat-num">4.9★</div>
          <div class="stat-label">Rating pelanggan</div>
        </div>
        <div class="stat-item">
          <div class="stat-num">5000+</div>
          <div class="stat-label">Pelanggan puas</div>
        </div>
      </div>
    </div>

    <div class="hero-visual">
      <div style="position: relative;">
        <div class="hero-plate">🍛</div>
        <div class="floating-pill pill-1">🌿 Bahan Segar</div>
        <div class="floating-pill pill-2">⚡ Cepat Saji</div>
        <div class="floating-pill pill-3">❤️ Dibuat dengan Cinta</div>
      </div>
    </div>
  </section>
</template>

<script setup>
// No props needed; self-contained hero section
</script>

<style scoped>
.hero {
  min-height: 100vh;
  display: flex;
  align-items: center;
  padding: 100px 5vw 60px;
  position: relative;
  overflow: hidden;
}

.hero-bg {
  position: absolute;
  inset: 0;
  z-index: 0;
  background:
    radial-gradient(ellipse 80% 60% at 70% 50%, #F2C47E33 0%, transparent 70%),
    radial-gradient(ellipse 50% 40% at 20% 80%, #4A7C5920 0%, transparent 60%),
    var(--cream);
}

.hero-content {
  position: relative;
  z-index: 1;
  max-width: 600px;
}

.hero-badge {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  background: var(--amber-pale);
  color: var(--brown-mid);
  border-radius: 50px;
  padding: 6px 16px;
  font-size: 0.8rem;
  font-weight: 600;
  margin-bottom: 24px;
  letter-spacing: 0.5px;
}

.hero-badge::before {
  content: '★';
  color: var(--amber);
  font-size: 0.75rem;
}

.hero h1 {
  font-family: 'Playfair Display', serif;
  font-size: clamp(2.6rem, 6vw, 4.2rem);
  line-height: 1.15;
  color: var(--brown-deep);
  margin-bottom: 20px;
}

.hero h1 em {
  font-style: italic;
  color: var(--amber);
}

.hero p {
  font-size: 1.05rem;
  color: var(--text-muted);
  line-height: 1.75;
  margin-bottom: 36px;
  max-width: 480px;
}

.hero-actions {
  display: flex;
  gap: 14px;
  flex-wrap: wrap;
}

.hero-stats {
  display: flex;
  gap: 40px;
  margin-top: 52px;
  flex-wrap: wrap;
}

.stat-num {
  font-family: 'Playfair Display', serif;
  font-size: 2rem;
  font-weight: 700;
  color: var(--brown-deep);
  line-height: 1;
}

.stat-label {
  font-size: 0.8rem;
  color: var(--text-muted);
  margin-top: 4px;
}

/* Hero visual */
.hero-visual {
  position: absolute;
  right: 4vw;
  top: 50%;
  transform: translateY(-50%);
  width: min(420px, 44vw);
  z-index: 1;
}

.hero-plate {
  width: 100%;
  aspect-ratio: 1;
  background: radial-gradient(circle at 40% 40%, #F2C47E 0%, #D4893A 45%, #8B4513 100%);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: clamp(5rem, 12vw, 9rem);
  box-shadow: 0 32px 80px rgba(164, 96, 42, 0.35), 0 8px 24px rgba(59, 35, 20, 0.2);
  animation: float 4s ease-in-out infinite;
}

.floating-pill {
  position: absolute;
  background: var(--warm-white);
  border-radius: 50px;
  padding: 10px 16px;
  box-shadow: 0 8px 24px var(--shadow);
  font-size: 0.8rem;
  font-weight: 600;
  color: var(--brown-deep);
  display: flex;
  align-items: center;
  gap: 6px;
  animation: float 4s ease-in-out infinite;
}

.pill-1 { top: 12%;  left: -8%;  animation-delay: -1s;   }
.pill-2 { bottom: 18%; right: -5%; animation-delay: -2.5s; }
.pill-3 { top: 55%;  left: -12%; animation-delay: -0.5s; }

@keyframes float {
  0%, 100% { transform: translateY(0); }
  50%       { transform: translateY(-12px); }
}

@media (max-width: 900px) {
  .hero-visual { display: none; }
  .hero { padding: 90px 4vw 50px; }
  .hero-stats { gap: 24px; }
}
</style>