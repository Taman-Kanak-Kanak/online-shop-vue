<template>
  <div class="app-layout">
    <!-- Header -->
    <AppHeader 
      :sidebar-open="sidebarOpen"
      @toggle-sidebar="toggleSidebar"
      @toggle-wishlist="toggleWishlist"
      @toggle-cart="toggleCart"
      @search="handleSearch"
      @logout="handleLogout"
    />

    <!-- Sidebar -->
    <AppSidebar 
      :is-open="sidebarOpen"
      @close-sidebar="closeSidebar"
      @logout="handleLogout"
    />

    <!-- Main Content -->
    <main class="main-content" :class="{ 'sidebar-open': sidebarOpen }">
      <div class="content-wrapper">
        <!-- Breadcrumb -->
        <nav class="breadcrumb" v-if="breadcrumbs.length > 0">
          <ol class="breadcrumb-list">
            <li 
              v-for="(breadcrumb, index) in breadcrumbs" 
              :key="index"
              class="breadcrumb-item"
              :class="{ active: index === breadcrumbs.length - 1 }"
            >
              <router-link 
                v-if="index < breadcrumbs.length - 1" 
                :to="breadcrumb.path"
                class="breadcrumb-link"
              >
                {{ breadcrumb.name }}
              </router-link>
              <span v-else class="breadcrumb-current">
                {{ breadcrumb.name }}
              </span>
            </li>
          </ol>
        </nav>

        <!-- Page Content -->
        <div class="page-content">
          <router-view />
        </div>
      </div>
    </main>

    <!-- Floating Action Buttons -->
    <div class="floating-actions">
      <!-- Back to Top -->
      <button 
        class="fab back-to-top"
        @click="scrollToTop"
        :class="{ visible: showBackToTop }"
        title="Back to Top"
      >
        <svg width="20" height="20" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
          <path d="M18 15L12 9L6 15" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
      </button>

      <!-- Quick Cart -->
      <button 
        class="fab quick-cart"
        @click="toggleCart"
        title="Quick Cart"
      >
        <svg width="20" height="20" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
          <path d="M9 22C9.55228 22 10 21.5523 10 21C10 20.4477 9.55228 20 9 20C8.44772 20 8 20.4477 8 21C8 21.5523 8.44772 22 9 22Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
          <path d="M20 22C20.5523 22 21 21.5523 21 21C21 20.4477 20.5523 20 20 20C19.4477 20 19 20.4477 19 21C19 21.5523 19.4477 22 20 22Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
          <path d="M1 1H5L7.68 14.39C7.77144 14.8504 8.02191 15.264 8.38755 15.5583C8.75319 15.8526 9.2107 16.009 9.68 16H19.4C19.8693 16.009 20.3268 15.8526 20.6925 15.5583C21.0581 15.264 21.3086 14.8504 21.4 14.39L23 6H6" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
        <span class="fab-badge" v-if="cartCount > 0">{{ cartCount }}</span>
      </button>
    </div>

    <!-- Loading Overlay -->
    <div class="loading-overlay" v-if="isLoading">
      <div class="loading-spinner">
        <div class="spinner"></div>
        <p>Loading...</p>
      </div>
    </div>

    <!-- Toast Notifications -->
    <div class="toast-container">
      <div 
        v-for="toast in toasts" 
        :key="toast.id"
        class="toast"
        :class="toast.type"
        @click="removeToast(toast.id)"
      >
        <div class="toast-content">
          <div class="toast-icon">
            <svg v-if="toast.type === 'success'" width="20" height="20" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
              <path d="M22 11.08V12C21.9988 14.1564 21.3005 16.2547 20.0093 17.9818C18.7182 19.7088 16.9033 20.9725 14.8354 21.5839C12.7674 22.1953 10.5573 22.1219 8.53447 21.3746C6.51168 20.6273 4.78465 19.2461 3.61096 17.4371C2.43727 15.628 1.87979 13.4881 2.02168 11.3363C2.16356 9.18455 2.99721 7.13631 4.39828 5.49706C5.79935 3.85781 7.69279 2.71537 9.79619 2.24013C11.8996 1.7649 14.1003 1.98232 16.07 2.85999" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
              <polyline points="22,4 12,14.01 9,11.01" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
            </svg>
            <svg v-else-if="toast.type === 'error'" width="20" height="20" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
              <circle cx="12" cy="12" r="10" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
              <line x1="15" y1="9" x2="9" y2="15" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
              <line x1="9" y1="9" x2="15" y2="15" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
            </svg>
            <svg v-else-if="toast.type === 'warning'" width="20" height="20" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
              <path d="M10.29 3.86L1.82 18C1.64514 18.3024 1.55299 18.6453 1.55201 18.9945C1.55103 19.3437 1.64127 19.6871 1.81445 19.9905C1.98763 20.2939 2.23675 20.5467 2.53773 20.7238C2.83871 20.9009 3.18082 20.9961 3.53 21H20.47C20.8192 20.9961 21.1613 20.9009 21.4623 20.7238C21.7633 20.5467 22.0124 20.2939 22.1856 19.9905C22.3587 19.6871 22.449 19.3437 22.448 18.9945C22.447 18.6453 22.3549 18.3024 22.18 18L13.71 3.86C13.5318 3.56631 13.2807 3.32311 12.9812 3.15447C12.6817 2.98584 12.3438 2.89725 12 2.89725C11.6562 2.89725 11.3183 2.98584 11.0188 3.15447C10.7193 3.32311 10.4682 3.56631 10.29 3.86Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
              <line x1="12" y1="9" x2="12" y2="13" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
              <line x1="12" y1="17" x2="12.01" y2="17" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
            </svg>
            <svg v-else width="20" height="20" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
              <circle cx="12" cy="12" r="10" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
              <path d="M12 16V12" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
              <path d="M12 8H12.01" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
            </svg>
          </div>
          <div class="toast-message">
            <h4>{{ toast.title }}</h4>
            <p>{{ toast.message }}</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import AppHeader from './AppHeader.vue'
import AppSidebar from './AppSidebar.vue'

export default {
  name: 'AppLayout',
  components: {
    AppHeader,
    AppSidebar
  },
  data() {
    return {
      sidebarOpen: false,
      isLoading: false,
      showBackToTop: false,
      cartCount: 5,
      toasts: [],
      breadcrumbs: []
    }
  },
  mounted() {
    this.setupScrollListener()
    this.generateBreadcrumbs()
  },
  watch: {
    $route() {
      this.generateBreadcrumbs()
    }
  },
  methods: {
    toggleSidebar() {
      this.sidebarOpen = !this.sidebarOpen
    },
    closeSidebar() {
      this.sidebarOpen = false
    },
    toggleWishlist() {
      this.showToast('success', 'Wishlist', 'Wishlist opened!')
    },
    toggleCart() {
      this.showToast('info', 'Cart', 'Shopping cart opened!')
    },
    handleSearch(query) {
      this.showToast('info', 'Search', `Searching for: ${query}`)
    },
    handleLogout() {
      this.showToast('success', 'Logout', 'You have been logged out successfully!')
    },
    scrollToTop() {
      window.scrollTo({
        top: 0,
        behavior: 'smooth'
      })
    },
    setupScrollListener() {
      window.addEventListener('scroll', () => {
        this.showBackToTop = window.scrollY > 300
      })
    },
    generateBreadcrumbs() {
      const route = this.$route
      const breadcrumbs = []
      
      // Add home breadcrumb
      breadcrumbs.push({
        name: 'Home',
        path: '/'
      })
      
      // Add current route breadcrumb
      if (route.path !== '/') {
        const pathSegments = route.path.split('/').filter(segment => segment)
        let currentPath = ''
        
        pathSegments.forEach((segment, index) => {
          currentPath += `/${segment}`
          breadcrumbs.push({
            name: segment.charAt(0).toUpperCase() + segment.slice(1),
            path: currentPath
          })
        })
      }
      
      this.breadcrumbs = breadcrumbs
    },
    showToast(type, title, message) {
      const toast = {
        id: Date.now(),
        type,
        title,
        message
      }
      
      this.toasts.push(toast)
      
      // Auto remove after 5 seconds
      setTimeout(() => {
        this.removeToast(toast.id)
      }, 5000)
    },
    removeToast(id) {
      this.toasts = this.toasts.filter(toast => toast.id !== id)
    }
  }
}
</script>

<style scoped>
.app-layout {
  min-height: 100vh;
  background: #f8f9fa;
}

.main-content {
  margin-top: 70px;
  transition: margin-left 0.3s ease;
  min-height: calc(100vh - 70px);
}

.main-content.sidebar-open {
  margin-left: 0;
}

.content-wrapper {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
}

.breadcrumb {
  margin-bottom: 20px;
}

.breadcrumb-list {
  display: flex;
  align-items: center;
  gap: 8px;
  list-style: none;
  padding: 0;
  margin: 0;
  font-size: 14px;
}

.breadcrumb-item {
  display: flex;
  align-items: center;
}

.breadcrumb-item:not(:last-child)::after {
  content: '/';
  margin-left: 8px;
  color: #6c757d;
}

.breadcrumb-link {
  color: #667eea;
  text-decoration: none;
  transition: color 0.3s ease;
}

.breadcrumb-link:hover {
  color: #764ba2;
}

.breadcrumb-current {
  color: #6c757d;
  font-weight: 500;
}

.page-content {
  background: white;
  border-radius: 12px;
  padding: 30px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
}

.floating-actions {
  position: fixed;
  bottom: 30px;
  right: 30px;
  display: flex;
  flex-direction: column;
  gap: 15px;
  z-index: 1000;
}

.fab {
  width: 56px;
  height: 56px;
  border-radius: 50%;
  border: none;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 4px 20px rgba(102, 126, 234, 0.4);
  transition: all 0.3s ease;
  position: relative;
}

.fab:hover {
  transform: scale(1.1);
  box-shadow: 0 6px 25px rgba(102, 126, 234, 0.6);
}

.fab.visible {
  opacity: 1;
  visibility: visible;
}

.fab:not(.visible) {
  opacity: 0;
  visibility: hidden;
}

.fab-badge {
  position: absolute;
  top: -5px;
  right: -5px;
  background: #ff4757;
  color: white;
  border-radius: 50%;
  width: 20px;
  height: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 12px;
  font-weight: bold;
}

.loading-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(255, 255, 255, 0.9);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 9999;
}

.loading-spinner {
  text-align: center;
}

.spinner {
  width: 40px;
  height: 40px;
  border: 4px solid #f3f3f3;
  border-top: 4px solid #667eea;
  border-radius: 50%;
  animation: spin 1s linear infinite;
  margin: 0 auto 20px;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

.toast-container {
  position: fixed;
  top: 90px;
  right: 20px;
  z-index: 1001;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.toast {
  background: white;
  border-radius: 12px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
  padding: 16px;
  min-width: 300px;
  cursor: pointer;
  transition: all 0.3s ease;
  border-left: 4px solid #667eea;
}

.toast:hover {
  transform: translateX(-5px);
}

.toast.success {
  border-left-color: #28a745;
}

.toast.error {
  border-left-color: #dc3545;
}

.toast.warning {
  border-left-color: #ffc107;
}

.toast.info {
  border-left-color: #17a2b8;
}

.toast-content {
  display: flex;
  align-items: flex-start;
  gap: 12px;
}

.toast-icon {
  flex-shrink: 0;
  margin-top: 2px;
}

.toast.success .toast-icon {
  color: #28a745;
}

.toast.error .toast-icon {
  color: #dc3545;
}

.toast.warning .toast-icon {
  color: #ffc107;
}

.toast.info .toast-icon {
  color: #17a2b8;
}

.toast-message h4 {
  margin: 0 0 4px 0;
  font-size: 14px;
  font-weight: 600;
  color: #333;
}

.toast-message p {
  margin: 0;
  font-size: 13px;
  color: #666;
}

@media (max-width: 768px) {
  .content-wrapper {
    padding: 15px;
  }
  
  .page-content {
    padding: 20px;
  }
  
  .floating-actions {
    bottom: 20px;
    right: 20px;
  }
  
  .fab {
    width: 48px;
    height: 48px;
  }
  
  .toast-container {
    right: 15px;
    left: 15px;
  }
  
  .toast {
    min-width: auto;
  }
}
</style>
