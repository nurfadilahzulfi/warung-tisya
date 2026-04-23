<template>
  <div class="menu-card">
    <div class="card-img">
      <img :src="item.image" :alt="item.name" />
      <span v-if="item.badge" class="card-badge" :class="{ 'badge-new': item.badge === 'Baru' }">
        {{ item.badge }}
      </span>
    </div>
    <div class="card-body">
      <div class="card-name">{{ item.name }}</div>
      <div class="card-desc">{{ item.desc }}</div>
    </div>
  </div>
</template>

<script setup>
defineProps({
  item: { type: Object, required: true },
})
</script>

<style scoped>
.menu-card {
  background: var(--warm-white);
  border-radius: var(--radius);
  overflow: hidden;
  box-shadow: 0 2px 12px var(--shadow);
  transition: transform 0.25s, box-shadow 0.25s;
  cursor: pointer;
}

.menu-card:hover {
  transform: translateY(-6px);
  box-shadow: 0 16px 40px rgba(59, 35, 20, 0.18);
}

.card-img {
  width: 100%;
  aspect-ratio: 4 / 3;
  position: relative;
  overflow: hidden;
  background: var(--amber-pale);
}

.card-img img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  transition: transform 0.4s ease;
}

.menu-card:hover .card-img img {
  transform: scale(1.06);
}

.card-badge {
  position: absolute;
  top: 12px;
  left: 12px;
  background: var(--red);
  color: #fff;
  border-radius: 50px;
  padding: 3px 10px;
  font-size: 0.7rem;
  font-weight: 700;
  letter-spacing: 0.5px;
}

.badge-new {
  background: var(--green) !important;
}

.card-body {
  padding: 18px;
}

.card-name {
  font-family: 'Playfair Display', serif;
  font-size: 1.1rem;
  font-weight: 700;
  color: var(--brown-deep);
  margin-bottom: 5px;
}

.card-desc {
  font-size: 0.82rem;
  color: var(--text-muted);
  line-height: 1.6;
}


</style>