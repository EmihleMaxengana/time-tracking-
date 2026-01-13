<template>
  <div class="dashboard-container">
    <TopHeader 
      :user="user"
      :notifications="notifications"
      :isDarkMode="isDarkMode"
      @show-profile="showProfileModal"
      @open-settings="openSettings"
      @toggle-notifications="toggleNotifications"
      @mark-all-read="markAllNotificationAsRead"
      @mark-read="markNotificationAsRead"
      @toggle-dark-mode="toggleDarkMode"
      @navigate-dashboard="goToDashboard"
      @navigate-clockin="goToClockIn"
      @open-logout="openLogoutModal" />
    
    <main class="main-content">
      <router-view />
    </main>

    <ProfileModal 
      v-if="showProfileModalFlag"
      :user="user"
      @close="hideProfileModal" />
      
    <SettingsModal 
      v-if="showSettings"
      :user="user"
      @close="closeSettings"
      @save="saveSettings" />

    <LogoutModal
      v-if="showLogoutModal"
      @close="closeLogoutModal"
      @confirm-logout="handleLogout" />

    <!-- Notifications Modal -->
    <div v-if="showNotificationsModal" class="modal-overlay" @click="closeNotificationsModal">
      <div class="modal-content notifications-modal" @click.stop>
        <button class="close-btn" @click="closeNotificationsModal">×</button>
        <div class="modal-header">
          <h2>Notifications</h2>
          <button class="clear-btn" @click="markAllNotificationAsRead" v-if="unreadNotifications.length > 0">
            Mark all as read
          </button>
        </div>
        <div class="notifications-list">
          <div v-for="notification in notifications" 
               :key="notification.id" 
               class="notification-item"
               :class="{ unread: !notification.read }"
               @click="markNotificationAsRead(notification.id)">
            <div class="notification-icon">
              <span v-html="getNotificationIcon(notification.type)"></span>
            </div>
            <div class="notification-content">
              <p class="notification-text">{{ notification.text }}</p>
              <span class="notification-time">{{ notification.time }}</span>
            </div>
          </div>
          <div v-if="notifications.length === 0" class="empty-state">
            No notifications
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import TopHeader from '@/components/layout/TopHeader.vue'
import ProfileModal from '@/components/modals/ProfileModal.vue'
import SettingsModal from '@/components/modals/SettingsModal.vue'
import LogoutModal from '@/components/modals/LogoutModal.vue'

export default {
  name: 'DashboardLayout',
  components: {
    TopHeader,
    ProfileModal,
    SettingsModal,
    LogoutModal
  },
  data() {
    return {
      showProfileModalFlag: false,
      showSettings: false,
      showNotificationsModal: false,
      showLogoutModal: false,
      isDarkMode: false,
      user: {
        firstName: 'John',
        lastName: 'Doe',
        employeeId: 'EMP-2024-001',
        contactNo: '+1 (555) 123-4567',
        email: 'john.doe@company.com',
        position: 'Senior Administrator',
        employeeStatus: 'Active',
        dateHired: 'January 15, 2022',
        supervisorName: 'Sarah Johnson',
        leaveBalance: 15,
        username: 'johndoe_admin'
      },
      notifications: [
        {
          id: 1,
          type: 'info',
          text: 'Your leave request has been approved',
          time: '10 min ago',
          read: false
        },
        {
          id: 2,
          type: 'warning',
          text: 'Project deadline approaching',
          time: '1 hour ago',
          read: false
        },
        {
          id: 3,
          type: 'success',
          text: 'New team member joined',
          time: '2 hours ago',
          read: true
        },
        {
          id: 4,
          type: 'info',
          text: 'System maintenance scheduled',
          time: '1 day ago',
          read: true
        }
      ]
    }
  },
  computed: {
    userInitials() {
      return (this.user.firstName.charAt(0) + this.user.lastName.charAt(0)).toUpperCase()
    },
    unreadNotifications() {
      return this.notifications.filter(n => !n.read)
    }
  },
  mounted() {
    this.detectSystemTheme();
  },
  methods: {
    detectSystemTheme() {
      const savedTheme = localStorage.getItem("clockit-theme");
      if (savedTheme) {
        this.isDarkMode = savedTheme === "dark";
      } else {
        this.isDarkMode = window.matchMedia && window.matchMedia("(prefers-color-scheme: dark)").matches;
      }
      this.updateTheme();
    },
    updateTheme() {
      const theme = this.isDarkMode ? "dark" : "light";
      document.documentElement.setAttribute("data-theme", theme);
      localStorage.setItem("clockit-theme", theme);
    },
    toggleDarkMode() {
      this.isDarkMode = !this.isDarkMode;
      this.updateTheme();
    },
    showProfileModal() {
      this.showProfileModalFlag = true;
    },
    hideProfileModal() {
      this.showProfileModalFlag = false;
    },
    openSettings() {
      this.showSettings = true;
    },
    closeSettings() {
      this.showSettings = false;
    },
    saveSettings(settings) {
      Object.assign(this.user, settings);
      alert('Settings saved successfully!');
      this.closeSettings();
    },
    toggleNotifications() {
      this.showNotificationsModal = true;
    },
    closeNotificationsModal() {
      this.showNotificationsModal = false;
    },
    markAllNotificationAsRead() {
      this.notifications.forEach(notification => notification.read = true);
      this.closeNotificationsModal();
    },
    markNotificationAsRead(id) {
      const notification = this.notifications.find(n => n.id === id);
      if (notification) notification.read = true;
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
    openLogoutModal() {
      this.showLogoutModal = true;
    },
    closeLogoutModal() {
      this.showLogoutModal = false;
    },
    handleLogout() {
      alert('Logging out...');
      this.closeLogoutModal();
    },
    goToDashboard() {
      if (this.$route.path !== '/dashboard' && this.$route.path !== '/') {
        this.$router.push('/dashboard');
      }
    },
    goToClockIn() {
      if (this.$route.path !== '/clock-in') {
        this.$router.push('/clock-in');
      }
    }
  }
}
</script>

<style scoped>
.dashboard-container {
  min-height: 100vh;
  background: var(--background-color);
  transition: all 0.3s ease;
  display: flex;
  flex-direction: column;
}

.main-content {
  flex: 1;
  padding: 20px;
  background: transparent;
  margin-top: 0;
}


.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.notifications-modal {
  width: 90%;
  max-width: 500px;
  background: var(--panel-bg);
  border-radius: 12px;
  box-shadow: var(--shadow);
  position: relative;
  max-height: 80vh;
  overflow-y: auto;
}

.close-btn {
  position: absolute;
  top: 15px;
  right: 20px;
  background: none;
  border: none;
  font-size: 28px;
  cursor: pointer;
  color: var(--text-secondary);
  width: 30px;
  height: 30px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  transition: all 0.3s;
  z-index: 10;
}

.close-btn:hover {
  background: var(--input-bg);
  color: var(--text-primary);
}

.modal-header {
  padding: 20px;
  border-bottom: 1px solid var(--border-color);
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.modal-header h2 {
  margin: 0;
  font-size: 1.5em;
  color: var(--text-primary);
}

.clear-btn {
  background: none;
  border: none;
  color: var(--primary-color);
  font-size: 0.9em;
  cursor: pointer;
  font-weight: 500;
}

.clear-btn:hover {
  text-decoration: underline;
}

.notifications-list {
  max-height: 400px;
  overflow-y: auto;
  padding: 0;
}

.notification-item {
  padding: 12px 20px;
  border-bottom: 1px solid var(--border-color);
  cursor: pointer;
  transition: background-color 0.2s;
  display: flex;
  gap: 12px;
}

.notification-item:hover {
  background: var(--input-bg);
}

.notification-item.unread {
  background: rgba(6, 195, 167, 0.1);
}

.notification-icon {
  font-size: 1.2em;
  flex-shrink: 0;
}

.notification-content {
  flex: 1;
}

.notification-text {
  color: var(--text-primary);
  font-size: 0.9em;
  margin-bottom: 4px;
  line-height: 1.4;
}

.notification-time {
  color: var(--text-light);
  font-size: 0.8em;
}

.empty-state {
  padding: 40px 20px;
  text-align: center;
  color: var(--text-light);
  font-size: 0.9em;
}

/* Responsive Design */
@media (max-width: 768px) {
  .main-content {
    padding: 16px;
  }
  
  .notifications-modal {
    width: 95%;
    margin: 20px;
  }
}

@media (max-width: 480px) {
  .main-content {
    padding: 12px;
  }
}
</style>