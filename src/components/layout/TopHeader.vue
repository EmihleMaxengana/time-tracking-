<template>
  <header class="top-header">
    <div class="header-content">
      <div class="header-left">
        <div class="logo-placeholder" @click="goToDashboard">
          <div class="logo-image">
            <div class="logo-icon">
              <img src="@/assets/project.png" alt="Logo" class="logo-img"/>
            </div>
          </div>
        </div>
        
        <nav class="header-nav">
          <button 
            class="nav-link" 
            :class="{ active: $route.path === '/dashboard' }"
            @click="goToDashboard">
            📊 Dashboard
          </button>
          <button 
            class="nav-link" 
            :class="{ active: $route.path === '/clock-in' }"
            @click="goToClockIn">
            ⏱️ Time Tracking
          </button>
        </nav>
      </div>
      
      <div class="header-right desktop-view">
        <div class="user-welcome-container" 
             @mouseenter="showWelcomeDropdown = true" 
             @mouseleave="showWelcomeDropdown = false">
          
          <div class="welcome-text">
            Welcome, {{ user.firstName }} {{ user.lastName }}
          </div>

          <div class="welcome-dropdown" v-if="showWelcomeDropdown">
            <button class="dropdown-item" @click="toggleDarkMode">
              <span class="dropdown-icon">{{ darkModeActive ? '☀️' : '🌙' }}</span>
              <span class="dropdown-text">{{ darkModeActive ? 'Light Mode' : 'Dark Mode' }}</span>
            </button>
            
            <button class="dropdown-item" @click="openSettings">
              <span class="dropdown-icon">⚙️</span>
              <span class="dropdown-text">Settings</span>
            </button>
            
            <button class="dropdown-item" @click="toggleNotifications">
              <span class="dropdown-icon">🔔</span>
              <span class="dropdown-text">Notifications</span>
              <span class="dropdown-badge" v-if="unreadNotificationsCount > 0">
                {{ unreadNotificationsCount }}
              </span>
            </button>

            <button class="dropdown-item logout-item" @click="handleLogout">
              <span class="dropdown-icon">🚪</span>
              <span class="dropdown-text">Logout</span>
            </button>
          </div>
        </div>

        <div class="user-avatar" @click="showProfile">
          {{ userInitials }}
        </div>
      </div>

      <div class="mobile-view">
        <div class="mobile-header">
          <button class="mobile-menu-btn" @click="toggleMobileMenu">
            <span class="menu-icon">☰</span>
          </button>
          <div class="mobile-user-avatar" @click="showProfile">
            {{ userInitials }}
          </div>
        </div>
      </div>
    </div>

    <div v-if="showMobileMenu" class="mobile-menu-overlay" @click="closeMobileMenu">
      <div class="mobile-menu-content" @click.stop>
        <div class="mobile-menu-header">
          <div class="mobile-user-info">
            <div class="mobile-user-avatar-large">{{ userInitials }}</div>
            <div class="mobile-user-details">
              <div class="mobile-user-name">{{ user.firstName }} {{ user.lastName }}</div>
              <div class="mobile-user-role">{{ user.position }}</div>
            </div>
          </div>
          <button class="close-mobile-menu" @click="closeMobileMenu">×</button>
        </div>

        <div class="mobile-nav-section">
          <h3 class="mobile-nav-title">Navigation</h3>
          <button 
            class="mobile-menu-item" 
            :class="{ active: $route.path === '/dashboard' }"
            @click="goToDashboard">
            <span class="mobile-menu-icon">📊</span>
            <span class="mobile-menu-text">Dashboard</span>
          </button>
          <button 
            class="mobile-menu-item" 
            :class="{ active: $route.path === '/clock-in' }"
            @click="goToClockIn">
            <span class="mobile-menu-icon">⏱️</span>
            <span class="mobile-menu-text">Time Tracking</span>
          </button>
          <button class="mobile-menu-item" @click="openSettings">
            <span class="mobile-menu-icon">⚙️</span>
            <span class="mobile-menu-text">Settings</span>
          </button>
        </div>

        <div class="mobile-menu-actions">
          <button class="mobile-menu-item" @click="toggleDarkMode">
            <span class="mobile-menu-icon">{{ darkModeActive ? '☀️' : '🌙' }}</span>
            <span class="mobile-menu-text">{{ darkModeActive ? 'Light Mode' : 'Dark Mode' }}</span>
          </button>
          
          <button class="mobile-menu-item" @click="toggleNotificationsInMenu">
            <span class="mobile-menu-icon">🔔</span>
            <span class="mobile-menu-text">Notifications</span>
            <span class="mobile-badge" v-if="unreadNotificationsCount > 0">
              {{ unreadNotificationsCount }}
            </span>
          </button>

          <div class="mobile-notifications-list" v-if="showNotificationsInMenu">
            <div v-for="notification in notifications" 
                 :key="notification.id" 
                 class="mobile-notification-item"
                 :class="{ unread: !notification.read }"
                 @click="markAsRead(notification.id)">
              <div class="mobile-notification-icon">
                <span v-html="getNotificationIcon(notification.type)"></span>
              </div>
              <div class="mobile-notification-content">
                <p class="mobile-notification-text">{{ notification.text }}</p>
                <span class="mobile-notification-time">{{ notification.time }}</span>
              </div>
            </div>
            <div v-if="notifications.length === 0" class="mobile-empty-state">
              No notifications
            </div>
            <button class="mobile-mark-all-read" @click="markAllAsRead" v-if="unreadNotifications.length > 0">
              Mark all as read
            </button>
          </div>

          <button class="mobile-menu-item logout-mobile" @click="handleLogout">
            <span class="mobile-menu-icon">🚪</span>
            <span class="mobile-menu-text">Logout</span>
          </button>
        </div>
      </div>
    </div>
  </header>
</template>

<script>
export default {
  name: 'TopHeader',
  props: {
    user: Object,
    notifications: Array,

    isDarkMode: {
      type: [Boolean, Object],
      default: false
    }
  },

  data() {
    return {
      isMobile: false,
      showMobileMenu: false,
      showNotificationsInMenu: false,
      showWelcomeDropdown: false
    }
  },
  computed: {
    currentRouteName() {
      return this.$route?.name || 'Dashboard'
    },
    darkModeActive() {
      return this.isDarkMode && typeof this.isDarkMode === 'object' && 'value' in this.isDarkMode
        ? this.isDarkMode.value
        : !!this.isDarkMode
    },
    userInitials() {
      return (this.user.firstName.charAt(0) + this.user.lastName.charAt(0)).toUpperCase()
    },
    unreadNotificationsCount() {
      return this.notifications.filter(n => !n.read).length
    },
    unreadNotifications() {
      return this.notifications.filter(notification => !notification.read)
    }
  },
  mounted() {
    this.checkMobile();
    window.addEventListener('resize', this.checkMobile);
  },
  beforeUnmount() {
    window.removeEventListener('resize', this.checkMobile);
  },
  methods: {
    checkMobile() {
      this.isMobile = window.innerWidth <= 768;
    },
    toggleMobileMenu() {
      this.showMobileMenu = !this.showMobileMenu;
      if (!this.showMobileMenu) {
        this.showNotificationsInMenu = false;
      }
    },
    closeMobileMenu() {
      this.showMobileMenu = false;
      this.showNotificationsInMenu = false;
    },
    openSettings() {
      this.$emit('open-settings');
      this.showWelcomeDropdown = false;
      this.closeMobileMenu();
    },
    showProfile() {
      this.$emit('show-profile');
    },
    handleLogout() {
      this.$emit('open-logout');
      this.showWelcomeDropdown = false;
    },
    toggleNotifications() {
      this.$emit('toggle-notifications');
      this.showWelcomeDropdown = false;
    },
    toggleNotificationsInMenu() {
      this.showNotificationsInMenu = !this.showNotificationsInMenu;
    },
    markAsRead(notificationId) {
      this.$emit('mark-read', notificationId);
    },
    markAllAsRead() {
      this.$emit('mark-all-read');
      this.showNotificationsInMenu = false;
    },
    getNotificationIcon(type) {
      const icons = {
        info: 'ℹ️',
        warning: '⚠️',
        success: '✅',
        error: '❌'
      }
      return icons[type] || '🔔'
    },
    
    toggleDarkMode() {
      this.$emit('toggle-dark-mode');
      this.showWelcomeDropdown = false;
      this.closeMobileMenu();
    },
    
    goToDashboard() {
      this.$emit('navigate-dashboard');
      this.closeMobileMenu();
    },

    goToClockIn() {
      this.$emit('navigate-clockin');
      this.closeMobileMenu();
    }
  },
  emits: ['show-profile', 'open-settings', 'toggle-notifications', 'mark-all-read', 'mark-read', 'toggle-dark-mode', 'navigate-dashboard', 'open-logout', 'navigate-clockin']
}
</script>

<style scoped>
.top-header {
  background: var(--header-bg);
  box-shadow: var(--shadow);
  border-bottom: 1px solid var(--border-color);
  position: relative;
  z-index: 100;
  transition: background-color 0.3s ease, border-color 0.3s ease;
}

.header-content {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 20px;
  min-height: 80px;
}

.header-left {
  display: flex;
  align-items: center;
  gap: 40px;
}

.logo-placeholder {
  display: flex;
  align-items: center;
  cursor: pointer;
  transition: opacity 0.3s ease;
  padding: 8px 12px;
  border-radius: 8px;
}

/* .logo-placeholder:hover {
  opacity: 0.8;
  background: var(--input-bg);
} */

.logo-image {
  width: 180px; 
  height: 180px; 
  border-radius: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}

.logo-icon {
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.logo-img {
  width: 100%;
  height: 100%;
  object-fit: contain;
  border-radius: 6px;
}

.header-nav {
  display: flex;
  align-items: center;
  gap: 8px;
}

.nav-link {
  background: none;
  border: none;
  color: var(--text-primary);
  padding: 12px 20px;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s ease;
  font-family: 'Inter', sans-serif;
  font-size: 0.95em;
  font-weight: 500;
  display: flex;
  align-items: center;
  gap: 8px;
}

.nav-link:hover {
  background: var(--input-bg);
  transform: translateY(-1px);
}

.nav-link.active {
  background: var(--primary-color);
  color: white;
}

.desktop-view {
  display: flex;
  align-items: center;
  gap: 20px;
}

.user-welcome-container {
  position: relative;
  display: flex;
  align-items: center;
}

.welcome-text {
  color: var(--text-primary);
  font-weight: 500;
  font-size: 0.95em;
  font-family: 'Inter', sans-serif;
  cursor: pointer;
  padding: 12px 16px;
  border-radius: 8px;
  transition: background-color 0.3s ease;
}

.welcome-text:hover {
  background: var(--input-bg);
}

.welcome-dropdown {
  position: absolute;
  top: 100%;
  right: 0;
  background: var(--panel-bg);
  border-radius: 8px;
  box-shadow: var(--shadow);
  border: 1px solid var(--border-color);
  z-index: 1000;
  margin-top: 4px;
  min-width: 220px;
  animation: dropdownFadeIn 0.2s ease;
  overflow: hidden;
}

@keyframes dropdownFadeIn {
  from { opacity: 0; transform: translateY(-10px); }
  to { opacity: 1; transform: translateY(0); }
}

.dropdown-item {
  width: 100%;
  background: none;
  border: none;
  padding: 14px 18px;
  display: flex;
  align-items: center;
  gap: 12px;
  cursor: pointer;
  transition: background-color 0.3s ease;
  font-family: 'Inter', sans-serif;
  font-size: 0.95em;
  color: var(--text-primary);
  border-bottom: 1px solid var(--border-color);
}

.dropdown-item:last-child {
  border-bottom: none;
}

.dropdown-item:hover {
  background: var(--input-bg);
}

.dropdown-icon {
  font-size: 1.2em;
  width: 22px;
  text-align: center;
}

.dropdown-text {
  flex: 1;
  text-align: left;
}

.dropdown-badge {
  background: #ff4757;
  color: white;
  border-radius: 50%;
  width: 22px;
  height: 22px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 0.75em;
  font-weight: 600;
}

.logout-item {
  color: #ef4444;
}

.logout-item:hover {
  background: rgba(239, 68, 68, 0.1);
}

.user-avatar {
  width: 45px;
  height: 45px;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--primary-color), var(--primary-dark));
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 700;
  font-size: 1em;
  cursor: pointer;
  border: 2px solid var(--primary-light);
  font-family: 'Poppins', sans-serif;
  transition: transform 0.3s ease;
  flex-shrink: 0;
}

.user-avatar:hover {
  transform: scale(1.05);
}

.mobile-view {
  display: none;
}

.mobile-header {
  display: flex;
  align-items: center;
  gap: 12px;
}

.mobile-user-avatar {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--primary-color), var(--primary-dark));
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 700;
  font-size: 0.9em;
  cursor: pointer;
  border: 2px solid var(--primary-light);
  font-family: 'Poppins', sans-serif;
  flex-shrink: 0;
}

.mobile-menu-btn {
  background: var(--input-bg);
  border: 1px solid var(--border-color);
  color: var(--text-primary);
  width: 40px;
  height: 40px;
  border-radius: 8px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.2em;
  transition: all 0.3s ease;
  flex-shrink: 0;
}

.mobile-menu-btn:hover {
  background: var(--panel-bg);
}

.mobile-menu-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.5);
  z-index: 1000;
  display: flex;
  justify-content: flex-end;
}

.mobile-menu-content {
  width: 300px;
  height: 100%;
  background: var(--panel-bg);
  box-shadow: -2px 0 10px rgba(0, 0, 0, 0.3);
  animation: slideInRight 0.3s ease;
  overflow-y: auto;
}

.mobile-menu-header {
  padding: 20px;
  border-bottom: 1px solid var(--border-color);
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.mobile-user-info {
  display: flex;
  align-items: center;
  gap: 15px;
}

.mobile-user-avatar-large {
  width: 50px;
  height: 50px;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--primary-color), var(--primary-dark));
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 600;
  font-size: 1.1em;
}

.mobile-user-details {
  display: flex;
  flex-direction: column;
}

.mobile-user-name {
  color: var(--text-primary);
  font-weight: 600;
  font-size: 0.95em;
}

.mobile-user-role {
  color: var(--text-secondary);
  font-size: 0.8em;
}

.close-mobile-menu {
  background: none;
  border: none;
  color: var(--text-primary);
  font-size: 1.8em;
  cursor: pointer;
  width: 35px;
  height: 35px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.mobile-nav-section {
  padding: 20px 0;
  border-bottom: 1px solid var(--border-color);
}

.mobile-nav-title {
  color: var(--text-secondary);
  font-size: 0.9em;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  padding: 0 20px 10px;
  margin: 0;
}

.mobile-menu-actions {
  padding: 20px 0;
}

.mobile-menu-item {
  width: 100%;
  background: none;
  border: none;
  color: var(--text-primary);
  padding: 14px 20px;
  display: flex;
  align-items: center;
  gap: 15px;
  cursor: pointer;
  transition: background 0.3s ease;
  font-size: 0.95em;
  position: relative;
  border-bottom: 1px solid var(--border-color);
}

.mobile-menu-item.active {
  background: rgba(6, 195, 167, 0.2);
  border-left: 4px solid var(--primary-color);
}

.mobile-menu-item:hover {
  background: var(--input-bg);
}

.mobile-menu-icon {
  font-size: 1.2em;
  width: 20px;
  text-align: center;
}

.logout-mobile {
  color: #ef4444;
}

.mobile-badge {
  background: #ff4757;
  color: white;
  border-radius: 50%;
  width: 20px;
  height: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 0.7em;
  font-weight: 600;
  margin-left: auto;
}

.mobile-notifications-list {
  background: var(--input-bg);
  margin: 0 20px 15px;
  border-radius: 10px;
  overflow: hidden;
  border: 1px solid var(--border-color);
}

.mobile-notification-item {
  padding: 12px 15px;
  border-bottom: 1px solid var(--border-color);
  cursor: pointer;
  display: flex;
  gap: 12px;
  align-items: flex-start;
}

.mobile-notification-item:last-child {
  border-bottom: none;
}

.mobile-notification-item.unread {
  background: rgba(6, 195, 167, 0.1);
}

.mobile-notification-icon {
  font-size: 1.1em;
  margin-top: 2px;
}

.mobile-notification-content {
  flex: 1;
}

.mobile-notification-text {
  color: var(--text-primary);
  font-size: 0.85em;
  margin-bottom: 4px;
  line-height: 1.4;
}

.mobile-notification-time {
  color: var(--text-secondary);
  font-size: 0.75em;
}

.mobile-empty-state {
  padding: 20px 15px;
  text-align: center;
  color: var(--text-secondary);
  font-size: 0.85em;
}

.mobile-mark-all-read {
  width: 100%;
  background: var(--input-bg);
  border: none;
  color: var(--text-primary);
  padding: 10px 15px;
  cursor: pointer;
  font-size: 0.85em;
  transition: background 0.3s ease;
  border-top: 1px solid var(--border-color);
}

.mobile-mark-all-read:hover {
  background: var(--border-color);
}

@keyframes slideInRight {
  from {
    transform: translateX(100%);
  }
  to {
    transform: translateX(0);
  }
}

@media (max-width: 768px) {
  .desktop-view {
    display: none;
  }
  
  .mobile-view {
    display: flex;
  }

  .header-content {
    padding: 0 16px;
    min-height: 70px;
  }

  .header-left {
    gap: 20px;
  }

  .logo-image {
    width: 150px;
    height: 150px;
  }

  .header-nav {
    display: none;
  }

  .mobile-user-avatar {
    width: 40px;
    height: 40px;
  }

  .mobile-menu-btn {
    width: 40px;
    height: 40px;
  }
}

@media (max-width: 480px) {
  .mobile-menu-content {
    width: 100%;
  }

  .header-content {
    padding: 0 12px;
    min-height: 60px;
  }

  .logo-image {
    width: 135px;
    height: 135px;
  }

  .mobile-user-avatar {
    width: 35px;
    height: 35px;
  }

  .mobile-menu-btn {
    width: 35px;
    height: 35px;
    font-size: 1.1em;
  }
  
  .mobile-menu-header {
    padding: 15px;
  }
  
  .mobile-menu-actions {
    padding: 15px 0;
  }
  
  .mobile-menu-item {
    padding: 12px 15px;
  }
}
</style>