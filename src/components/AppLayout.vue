<template>
  <div class="app-layout">
    <!-- Header -->
    <AppHeader :sidebar-open="sidebarOpen" @toggle-sidebar="toggleSidebar" @toggle-wishlist="toggleWishlist"
      @toggle-cart="toggleCart" @search="handleSearch" @logout="handleLogout" />


    <!-- Main Content -->
    <main class="main-content" :class="{ 'sidebar-open': sidebarOpen }">
      <!-- Page Content -->
      <div class="page-content">
        <router-view />
      </div>
    </main>
    <!-- Loading Overlay -->
    <div class="loading-overlay" v-if="isLoading">
      <div class="loading-spinner">
        <div class="spinner"></div>
        <p>Loading...</p>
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
  transition: margin-left 0.3s ease;
  min-height: 100vh;
}

.page-content {
  background: white;
}

.floating-actions {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  padding: 0.5rem 5rem;
  border-bottom: 1px solid #e0e0e0;
}

.fab {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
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
  0% {
    transform: rotate(0deg);
  }

  100% {
    transform: rotate(360deg);
  }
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
