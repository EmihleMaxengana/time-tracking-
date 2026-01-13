<template>
  <div class="notification-container">
    <button class="secondary-btn" @click.stop="toggleNotifications" title="Notifications">
      <span class="btn-icon">🔔</span>
      <span class="btn-text">Notifications</span>
      <span class="notification-count" v-if="unreadNotifications.length > 0">
        {{ unreadNotifications.length }}
      </span>
    </button>
    
    <div class="notifications-dropdown" v-if="showNotifications" @click.stop>
      <div class="dropdown-header">
        <h3>Notifications</h3>
        <button class="clear-btn" @click="markAllAsRead" v-if="unreadNotifications.length > 0">
          Mark all as read
        </button>
      </div>
      <div class="notifications-list">
        <div v-for="notification in notifications" 
             :key="notification.id" 
             class="notification-item"
             :class="{ unread: !notification.read }"
             @click="markAsRead(notification.id)">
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
</template>

<script>
export default {
  name: 'NotificationsDropdown',
  props: {
    notifications: Array
  },
  data() {
    return {
      showNotifications: false
    }
  },
  computed: {
    unreadNotifications() {
      return this.notifications.filter(notification => !notification.read)
    }
  },
  methods: {
    toggleNotifications() {
      this.showNotifications = !this.showNotifications
    },
    markAsRead(notificationId) {
      this.$emit('mark-read', notificationId)
    },
    markAllAsRead() {
      this.$emit('mark-all-read')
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
    closeDropdown() {
      this.showNotifications = false
    }
  },
  mounted() {
    document.addEventListener('click', this.closeDropdown)
  },
  beforeUnmount() {
    document.removeEventListener('click', this.closeDropdown)
  },
  emits: ['mark-all-read', 'mark-read']
}
</script>

<style scoped>
.notification-container {
  position: relative;
}

.secondary-btn {
  position: relative;
  background: rgba(255, 255, 255, 0.1);
  border: 1px solid rgba(255, 255, 255, 0.2);
  color: white;
  padding: 8px 16px;
  border-radius: 6px;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 6px;
  transition: all 0.3s ease;
  font-weight: 500;
  font-family: 'Inter', sans-serif;
  font-size: 0.9em;
}

.secondary-btn:hover {
  background: rgba(255, 255, 255, 0.2);
  transform: scale(1.05);
}

.notification-count {
  background: #ff4757;
  color: white;
  border-radius: 50%;
  width: 20px;
  height: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 0.7em;
  font-weight: 700;
  margin-left: 4px;
}

.notifications-dropdown {
  position: absolute;
  top: 100%;
  right: 0;
  width: 320px;
  background: white;
  border-radius: 12px;
  box-shadow: 0 10px 25px rgba(0,0,0,0.15);
  border: 1px solid rgba(0,0,0,0.06);
  z-index: 100;
  margin-top: 8px;
  animation: dropdownFadeIn 0.2s ease;
  overflow: hidden;
}

.dark-mode .notifications-dropdown {
  background: #2d2d2d;
  border-color: #444;
  box-shadow: 0 10px 25px rgba(0,0,0,0.3);
}

@keyframes dropdownFadeIn {
  from { opacity: 0; transform: translateY(-10px); }
  to { opacity: 1; transform: translateY(0); }
}

.dropdown-header {
  padding: 16px 18px;
  border-bottom: 1px solid rgba(229,231,235,0.8);
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: linear-gradient(180deg, rgba(250,250,250,0.7), rgba(245,245,245,0.6));
}

.dark-mode .dropdown-header {
  background: linear-gradient(180deg, #3d3d3d, #353535);
  border-bottom-color: #444;
}

.dropdown-header h3 {
  font-size: 1.1em;
  color: var(--text-primary);
  margin: 0;
}

.clear-btn {
  background: none;
  border: none;
  color: var(--primary-color);
  font-size: 0.85em;
  cursor: pointer;
  font-weight: 500;
}

.clear-btn:hover {
  text-decoration: underline;
}

.notifications-list {
  max-height: 300px;
  overflow-y: auto;
  background: white;
}

.dark-mode .notifications-list {
  background: #2d2d2d;
}

.notification-item {
  padding: 12px 16px;
  border-bottom: 1px solid var(--border-color);
  cursor: pointer;
  transition: background-color 0.2s;
  display: flex;
  gap: 12px;
}

.notification-item:hover {
  background: #f8fafc;
}

.dark-mode .notification-item:hover {
  background: #3d3d3d;
}

.notification-item.unread {
  background: #f0f9ff;
}

.dark-mode .notification-item.unread {
  background: #1e3a5f;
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
  padding: 24px 16px;
  text-align: center;
  color: var(--text-light);
  font-size: 0.9em;
}

@media (max-width: 768px) {
  .notifications-dropdown {
    width: 280px;
    right: 0;
  }

  .secondary-btn .btn-text {
    display: none;
  }

  .secondary-btn {
    padding: 8px;
    min-width: 40px;
    justify-content: center;
  }
}

/* Scrollbar styling */
.notifications-list::-webkit-scrollbar {
  width: 6px;
}

.notifications-list::-webkit-scrollbar-track {
  background: #f1f1f1;
  border-radius: 3px;
}

.dark-mode .notifications-list::-webkit-scrollbar-track {
  background: #3d3d3d;
}

.notifications-list::-webkit-scrollbar-thumb {
  background: #c1c1c1;
  border-radius: 3px;
}

.dark-mode .notifications-list::-webkit-scrollbar-thumb {
  background: #666;
}

.notifications-list::-webkit-scrollbar-thumb:hover {
  background: #a8a8a8;
}

.dark-mode .notifications-dropdown {
  background: var(--panel-bg);
  border-color: var(--border-color);
}

.dark-mode .dropdown-header {
  background: linear-gradient(180deg, #2d3a40, #253036);
  border-bottom-color: var(--border-color);
}

.dark-mode .dropdown-header h3 {
  color: var(--text-primary);
}

.dark-mode .notifications-list {
  background: var(--panel-bg);
}

.dark-mode .notification-item:hover {
  background: rgba(235, 255, 253, 0.05);
}

.dark-mode .notification-item.unread {
  background: rgba(6, 195, 167, 0.1);
}

.dark-mode .notification-text {
  color: var(--text-primary);
}

.dark-mode .notification-time {
  color: var(--text-secondary);
}

.dark-mode .empty-state {
  color: var(--text-secondary);
}

.dark-mode .notifications-list::-webkit-scrollbar-track {
  background: var(--input-bg);
}

.dark-mode .notifications-list::-webkit-scrollbar-thumb {
  background: var(--border-color);
}
</style>