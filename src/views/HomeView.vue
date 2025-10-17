<template>
  <div>
    <n-carousel show-arrow>
      <img class="carousel-img" src="https://naive-ui.oss-cn-beijing.aliyuncs.com/carousel-img/carousel1.jpeg">
      <img class="carousel-img" src="https://naive-ui.oss-cn-beijing.aliyuncs.com/carousel-img/carousel2.jpeg">
      <img class="carousel-img" src="https://naive-ui.oss-cn-beijing.aliyuncs.com/carousel-img/carousel3.jpeg">
      <img class="carousel-img" src="https://naive-ui.oss-cn-beijing.aliyuncs.com/carousel-img/carousel4.jpeg">
    </n-carousel>
  </div>
  <div class="content-main">
    <div v-for="(product, index) in products" :key="index" class="content-main-item">
      <div class="product-avatar" v-html="product.icon"></div>
      <div class="content-main-item-title">{{ product.name }}</div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';

const products = ref([
  {
    name: 'Smartphone',
    icon: `<svg width="80" height="80" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
      <rect x="5" y="2" width="14" height="20" rx="2" ry="2" fill="#4F46E5" stroke="#312E81" stroke-width="2"/>
      <rect x="6" y="4" width="12" height="14" rx="1" ry="1" fill="#1E1B4B"/>
      <circle cx="12" cy="19" r="1" fill="#312E81"/>
    </svg>`
  },
  {
    name: 'Laptop',
    icon: `<svg width="80" height="80" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
      <rect x="2" y="3" width="20" height="14" rx="2" ry="2" fill="#059669" stroke="#047857" stroke-width="2"/>
      <line x1="8" y1="21" x2="16" y2="21" stroke="#047857" stroke-width="2"/>
      <line x1="12" y1="17" x2="12" y2="21" stroke="#047857" stroke-width="2"/>
      <rect x="4" y="5" width="16" height="10" fill="#064E3B"/>
    </svg>`
  },
  {
    name: 'T-Shirt',
    icon: `<svg width="80" height="80" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
      <path d="M20.38 3.46L16 2L4 8L2 10L4 12L6 10L8 12L10 10L12 12L14 10L16 12L18 10L20 12L22 10L20.38 3.46Z" fill="#DC2626" stroke="#991B1B" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
      <path d="M8 12L6 14L8 16L10 14L8 12Z" fill="#FEF2F2" stroke="#991B1B" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
      <circle cx="12" cy="8" r="1" fill="#991B1B"/>
    </svg>`
  },
  {
    name: 'Headphones',
    icon: `<svg width="80" height="80" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
      <path d="M3 14V12C3 8.68629 5.68629 6 9 6H15C18.3137 6 21 8.68629 21 12V14" stroke="#7C3AED" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>
      <path d="M21 14V18C21 19.1046 20.1046 20 19 20H17C15.8954 20 15 19.1046 15 18V16" stroke="#7C3AED" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>
      <path d="M3 14V18C3 19.1046 3.89543 20 5 20H7C8.10457 20 9 19.1046 9 18V16" stroke="#7C3AED" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>
      <circle cx="6" cy="14" r="3" fill="#7C3AED"/>
      <circle cx="18" cy="14" r="3" fill="#7C3AED"/>
    </svg>`
  },
  {
    name: 'Sneakers',
    icon: `<svg width="80" height="80" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
      <path d="M3 8H21L19 20H5L3 8Z" fill="#F59E0B" stroke="#D97706" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
      <path d="M8 8V4C8 3.44772 8.44772 3 9 3H15C15.5523 3 16 3.44772 16 4V8" fill="#F59E0B" stroke="#D97706" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
      <circle cx="7" cy="16" r="1" fill="#D97706"/>
      <circle cx="17" cy="16" r="1" fill="#D97706"/>
    </svg>`
  },
  {
    name: 'Watch',
    icon: `<svg width="80" height="80" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
      <circle cx="12" cy="12" r="10" fill="#1F2937" stroke="#111827" stroke-width="2"/>
      <circle cx="12" cy="12" r="8" fill="#374151"/>
      <path d="M12 6V12L16 14" stroke="#F3F4F6" stroke-width="2" stroke-linecap="round"/>
      <circle cx="12" cy="12" r="1" fill="#F3F4F6"/>
      <path d="M12 2V4" stroke="#111827" stroke-width="2" stroke-linecap="round"/>
      <path d="M12 20V22" stroke="#111827" stroke-width="2" stroke-linecap="round"/>
      <path d="M4.93 4.93L6.34 6.34" stroke="#111827" stroke-width="2" stroke-linecap="round"/>
      <path d="M17.66 17.66L19.07 19.07" stroke="#111827" stroke-width="2" stroke-linecap="round"/>
    </svg>`
  },
  {
    name: 'Camera',
    icon: `<svg width="80" height="80" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
      <path d="M23 19C23 20.1046 22.1046 21 21 21H3C1.89543 21 1 20.1046 1 19V8C1 6.89543 1.89543 6 3 6H7L9 4H15L17 6H21C22.1046 6 23 6.89543 23 8V19Z" fill="#6B7280" stroke="#374151" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
      <circle cx="12" cy="13" r="4" fill="#1F2937" stroke="#111827" stroke-width="2"/>
      <circle cx="12" cy="13" r="2" fill="#F3F4F6"/>
    </svg>`
  },
  {
    name: 'Book',
    icon: `<svg width="80" height="80" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
      <path d="M4 19.5A2.5 2.5 0 0 1 6.5 17H20" stroke="#8B5CF6" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
      <path d="M6.5 2H20V22H6.5A2.5 2.5 0 0 1 4 19.5V4.5A2.5 2.5 0 0 1 6.5 2Z" fill="#8B5CF6" stroke="#7C3AED" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
      <path d="M8 6H16" stroke="#F3F4F6" stroke-width="1" stroke-linecap="round"/>
      <path d="M8 10H16" stroke="#F3F4F6" stroke-width="1" stroke-linecap="round"/>
      <path d="M8 14H12" stroke="#F3F4F6" stroke-width="1" stroke-linecap="round"/>
    </svg>`
  },
  {
    name: 'Gaming',
    icon: `<svg width="80" height="80" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
      <rect x="2" y="3" width="20" height="14" rx="2" ry="2" fill="#1F2937" stroke="#111827" stroke-width="2"/>
      <rect x="4" y="5" width="16" height="10" fill="#374151"/>
      <circle cx="8" cy="19" r="2" fill="#EF4444" stroke="#DC2626" stroke-width="2"/>
      <circle cx="16" cy="19" r="2" fill="#3B82F6" stroke="#2563EB" stroke-width="2"/>
      <rect x="10" y="17" width="4" height="4" fill="#6B7280"/>
      <circle cx="12" cy="10" r="1" fill="#F3F4F6"/>
    </svg>`
  },
  {
    name: 'Sunglasses',
    icon: `<svg width="80" height="80" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
      <path d="M17 10C17 13.866 13.866 17 10 17C6.13401 17 3 13.866 3 10C3 6.13401 6.13401 3 10 3C13.866 3 17 6.13401 17 10Z" fill="#1F2937" stroke="#111827" stroke-width="2"/>
      <path d="M21 10C21 13.866 17.866 17 14 17C10.134 17 7 13.866 7 10C7 6.13401 10.134 3 14 3C17.866 3 21 6.13401 21 10Z" fill="#1F2937" stroke="#111827" stroke-width="2"/>
      <path d="M10 7C10 7 10 9 8 9C6 9 6 7 6 7" stroke="#F3F4F6" stroke-width="1" stroke-linecap="round"/>
      <path d="M18 7C18 7 18 9 16 9C14 9 14 7 14 7" stroke="#F3F4F6" stroke-width="1" stroke-linecap="round"/>
      <path d="M10 10H14" stroke="#F3F4F6" stroke-width="1" stroke-linecap="round"/>
    </svg>`
  }
]);
</script>

<style scoped>
.carousel-img {
  width: 100%;
  height: 70vh;
  object-fit: cover;
}

.content-main {
  display: flex;
  align-items: center;
  justify-content: space-around;
  padding: 2rem 5rem;
}

.content-main-item {
  display: flex;
  align-items: center;
  flex-direction: column;
  gap: 1rem;
}

.content-main-item-title {
  font-size: 1.2rem;
  font-weight: 700;
  color: #333;
}

.product-avatar {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 100px;
  height: 100px;
  background: linear-gradient(135deg, #f8fafc 0%, #e2e8f0 100%);
  border-radius: 50%;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  cursor: pointer;
}

.product-avatar:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.15);
}
</style>
