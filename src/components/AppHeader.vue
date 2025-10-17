<template>
  <div>
    <div class="header-mini-guest">
      <div class="content-download-app">
        <n-icon size="20">
          <Phone24Regular />
        </n-icon>
        <div>Download Sideshope App</div>
      </div>
      <div class="content-sign-up">
        <a href="/signup" class="div-sign-up">Sign Up</a>
        <a href="/login" class="div-login">Login</a>
      </div>
    </div>
    <div class="header-main">
      <div class="content-logo">
        <n-image width="30" height="auto" :src="shopBag" preview-disabled />
        <span class="logo-text">SideShop</span>
      </div>
      <div class="content-search">
        <div class="search-container">
          <div class="category-dropdown">
            <n-select v-model:value="selectedCategory" :options="categoryOptions" placeholder="All Category"
              class="category-select" size="medium" :render-label="renderCategoryLabel" />
          </div>
          <div class="search-input-container">
            <n-input v-model:value="searchQuery" placeholder="Search product or brand here..." size="medium"
              class="search-input" @keyup.enter="handleSearch">
              <template #prefix>
                <n-icon size="20">
                  <Search20Regular />
                </n-icon>
              </template>
            </n-input>
          </div>
        </div>
      </div>
      <div class="action-header">
        <n-button text>
          <template #icon>
            <n-icon size="25" color="#BABDC5">
              <ShoppingBag />
            </n-icon>
          </template>
        </n-button>
        <n-button text>
          <template #icon>
            <n-icon size="25" color="#BABDC5">
              <BellFilled />
            </n-icon>
          </template>
        </n-button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, h } from 'vue';
import { Phone24Regular, Search20Regular } from '@vicons/fluent';
import { BellFilled } from '@vicons/antd';
import { ShoppingBag } from '@vicons/fa';
import { NIcon, NSelect, NInput } from 'naive-ui';
import shopBag from '../assets/shop-bag.svg';
const selectedCategory = ref('');
const searchQuery = ref('');

const categoryOptions = [
  {
    label: 'All Category',
    value: '',
    icon: `<svg width="20" height="20" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
      <path d="M3 7H21L19 21H5L3 7Z" stroke="#666" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
      <path d="M8 7V4C8 3.44772 8.44772 3 9 3H15C15.5523 3 16 3.44772 16 4V7" stroke="#666" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
    </svg>`
  },
  {
    label: 'Electronics',
    value: 'electronics',
    icon: `<svg width="20" height="20" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
      <rect x="2" y="3" width="20" height="14" rx="2" ry="2" stroke="#666" stroke-width="2"/>
      <line x1="8" y1="21" x2="16" y2="21" stroke="#666" stroke-width="2"/>
      <line x1="12" y1="17" x2="12" y2="21" stroke="#666" stroke-width="2"/>
    </svg>`
  },
  {
    label: 'Clothing',
    value: 'clothing',
    icon: `<svg width="20" height="20" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
      <path d="M20.38 3.46L16 2L4 8L2 10L4 12L6 10L8 12L10 10L12 12L14 10L16 12L18 10L20 12L22 10L20.38 3.46Z" stroke="#666" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
      <path d="M8 12L6 14L8 16L10 14L8 12Z" stroke="#666" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
    </svg>`
  },
  {
    label: 'Books',
    value: 'books',
    icon: `<svg width="20" height="20" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
      <path d="M4 19.5A2.5 2.5 0 0 1 6.5 17H20" stroke="#666" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
      <path d="M6.5 2H20V22H6.5A2.5 2.5 0 0 1 4 19.5V4.5A2.5 2.5 0 0 1 6.5 2Z" stroke="#666" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
    </svg>`
  },
  {
    label: 'Home & Garden',
    value: 'home',
    icon: `<svg width="20" height="20" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
      <path d="M3 9L12 2L21 9V20C21 20.5523 20.5523 21 20 21H4C3.44772 21 3 20.5523 3 20V9Z" stroke="#666" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
      <path d="M9 22V12H15V22" stroke="#666" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
    </svg>`
  },
  {
    label: 'Sports',
    value: 'sports',
    icon: `<svg width="20" height="20" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
      <circle cx="12" cy="12" r="10" stroke="#666" stroke-width="2"/>
      <path d="M8 14S9.5 16 12 16S16 14 16 14" stroke="#666" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
      <path d="M9 9H9.01" stroke="#666" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
      <path d="M15 9H15.01" stroke="#666" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
    </svg>`
  }
];

const renderCategoryLabel = (option) => {
  return h('div', { class: 'category-option' }, [
    h('span', { innerHTML: option.icon }),
    h('span', { class: 'category-label' }, option.label)
  ]);
};

const handleSearch = () => {
  console.log('Searching for:', searchQuery.value, 'in category:', selectedCategory.value);
  // Implementasi logika pencarian di sini
};
</script>

<style scoped>
.content-logo {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.logo-text {
  font-size: 1.5rem;
  font-weight: 600;
  color: #333;
}

.action-header {
  display: flex;
  align-items: center;
  gap: 2rem;
}

.header-mini-guest {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.5rem;
  background-color: #f7f7f7;
  padding: 0.3rem 5rem;
  border-bottom: 1px solid #e0e0e0;
}

.content-download-app {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.content-sign-up {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.div-login {
  border-left: 2px solid #adadad;
  padding-left: 0.5rem;
  text-decoration: none;
  color: #333;
  font-weight: 600;
  font-size: 0.9rem;
  cursor: pointer;
}

.div-sign-up {
  text-decoration: none;
  color: #333;
  font-weight: 600;
  font-size: 0.9rem;
}

.header-main {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.5rem;
  padding: 0.6rem 5rem;
  border-bottom: 1px solid #e0e0e0;
}

.content-search {
  flex: 1;
  max-width: 1000px;
  margin: 0 auto;
}

.search-container {
  display: flex;
  background: white;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  overflow: hidden;
  width: 100%;
  min-width: 600px;
}

.category-dropdown {
  flex: 0 0 auto;
  min-width: 150px;
  border-right: 1px solid #e0e0e0;
}

.category-select {
  width: 100%;
}

.category-select :deep(.n-base-selection) {
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
}

.category-select :deep(.n-base-selection .n-base-selection__border) {
  border: none !important;
}

.search-input-container {
  flex: 1;
  min-width: 0;
}

.search-input {
  width: 100%;
}

.search-input :deep(.n-input) {
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
}

.search-input :deep(.n-input .n-input__border) {
  border: none !important;
}

.search-input :deep(.n-input .n-input__state-border) {
  border: none !important;
}

.category-option {
  display: flex;
  align-items: center;
  gap: 8px;
}

.category-label {
  font-size: 14px;
  color: #333;
}
</style>
