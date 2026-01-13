<template>
  <div class="profile-modal" @click="$emit('close')">
    <div class="modal-content settings-modal" @click.stop>
      <button class="close-btn" @click="$emit('close')">×</button>
      <div class="modal-header">
        <div class="modal-avatar">{{ userInitials }}</div>
        <div class="modal-header-text">
          <h2>Account Settings</h2>
          <p>Update your password</p>
        </div>
      </div>
      <div class="modal-body">
        <form @submit.prevent="saveSettings">
          <div class="user-info-section">
            <h3>Personal Information</h3>
            <div class="read-only-info">
              <div class="info-item">
                <label>First Name</label>
                <div class="info-value">{{ user.firstName }}</div>
              </div>
              <div class="info-item">
                <label>Last Name</label>
                <div class="info-value">{{ user.lastName }}</div>
              </div>
              <div class="info-item">
                <label>Email Address</label>
                <div class="info-value">{{ user.email }}</div>
              </div>
              <div class="info-item">
                <label>Contact Number</label>
                <div class="info-value">{{ user.contactNo }}</div>
              </div>
            </div>
          </div>

          <!-- Password change section -->
          <div class="password-section">
            <h3>Change Password</h3>
            <div class="form-group">
              <label for="currentPassword">Current Password</label>
              <div class="password-input-container">
                <input 
                  :type="showCurrentPassword ? 'text' : 'password'" 
                  id="currentPassword" 
                  v-model="passwordForm.currentPassword" 
                  required
                  placeholder="Enter your current password"
                >
                <button 
                  type="button" 
                  class="password-toggle"
                  @click="togglePasswordVisibility('current')"
                >
                  <span v-if="showCurrentPassword">👁️</span>
                  <span v-else>👁️‍🗨️</span>
                </button>
              </div>
            </div>
            <div class="form-group">
              <label for="newPassword">New Password</label>
              <div class="password-input-container">
                <input 
                  :type="showNewPassword ? 'text' : 'password'" 
                  id="newPassword" 
                  v-model="passwordForm.newPassword" 
                  required
                  placeholder="Enter new password"
                  minlength="6"
                >
                <button 
                  type="button" 
                  class="password-toggle"
                  @click="togglePasswordVisibility('new')"
                >
                  <span v-if="showNewPassword">👁️</span>
                  <span v-else>👁️‍🗨️</span>
                </button>
              </div>
            </div>
            <div class="form-group">
              <label for="confirmPassword">Confirm New Password</label>
              <div class="password-input-container">
                <input 
                  :type="showConfirmPassword ? 'text' : 'password'" 
                  id="confirmPassword" 
                  v-model="passwordForm.confirmPassword" 
                  required
                  placeholder="Confirm new password"
                  :class="{ 'error': !passwordsMatch && passwordForm.confirmPassword }"
                >
                <button 
                  type="button" 
                  class="password-toggle"
                  @click="togglePasswordVisibility('confirm')"
                >
                  <span v-if="showConfirmPassword">👁️</span>
                  <span v-else>👁️‍🗨️</span>
                </button>
              </div>
              <div v-if="!passwordsMatch && passwordForm.confirmPassword" class="error-message">
                Passwords do not match
              </div>
            </div>
          </div>

          <div class="form-actions">
            <button type="button" class="btn-secondary" @click="$emit('close')">Cancel</button>
            <button 
              type="submit" 
              class="btn-primary"
              :disabled="!isFormValid"
            >
              Change Password
            </button>
          </div>
        </form>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'SettingsModal',
  props: {
    user: Object
  },
  data() {
    return {
      passwordForm: {
        currentPassword: '',
        newPassword: '',
        confirmPassword: ''
      },
      showCurrentPassword: false,
      showNewPassword: false,
      showConfirmPassword: false
    }
  },
  computed: {
    userInitials() {
      return (this.user.firstName.charAt(0) + this.user.lastName.charAt(0)).toUpperCase()
    },
    passwordsMatch() {
      return this.passwordForm.newPassword === this.passwordForm.confirmPassword
    },
    isFormValid() {
      return this.passwordForm.currentPassword && 
             this.passwordForm.newPassword && 
             this.passwordForm.confirmPassword &&
             this.passwordsMatch &&
             this.passwordForm.newPassword.length >= 6
    }
  },
  methods: {
    saveSettings() {
      if (!this.isFormValid) return
      
      this.$emit('save', {
        currentPassword: this.passwordForm.currentPassword,
        newPassword: this.passwordForm.newPassword
      })

      this.passwordForm = {
        currentPassword: '',
        newPassword: '',
        confirmPassword: ''
      }
      this.showCurrentPassword = false
      this.showNewPassword = false
      this.showConfirmPassword = false
    },
    togglePasswordVisibility(field) {
      if (field === 'current') {
        this.showCurrentPassword = !this.showCurrentPassword
      } else if (field === 'new') {
        this.showNewPassword = !this.showNewPassword
      } else if (field === 'confirm') {
        this.showConfirmPassword = !this.showConfirmPassword
      }
    }
  },
  emits: ['close', 'save']
}
</script>

<style scoped>
.profile-modal {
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
  backdrop-filter: blur(4px);
}

.settings-modal {
  max-width: 500px;
  width: 90%;
  background: var(--panel-bg);
  border-radius: 12px;
  box-shadow: var(--shadow);
  border: 1px solid var(--border-color);
  position: relative;
  max-height: 90vh;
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
  display: flex;
  align-items: center;
  padding: 30px 30px 20px;
  border-bottom: 1px solid var(--border-color);
}

.modal-avatar {
  width: 60px;
  height: 60px;
  border-radius: 50%;
  background: var(--primary-color);
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.5em;
  font-weight: bold;
  margin-right: 15px;
}

.modal-header-text h2 {
  margin: 0;
  font-size: 1.5em;
  color: var(--text-primary);
}

.modal-header-text p {
  margin: 5px 0 0;
  color: var(--text-secondary);
  font-size: 0.9em;
}

.modal-body {
  padding: 20px 30px 30px;
}

.user-info-section,
.password-section {
  margin-bottom: 30px;
}

.user-info-section h3,
.password-section h3 {
  margin: 0 0 15px 0;
  font-size: 1.1em;
  color: var(--text-primary);
  border-bottom: 1px solid var(--border-color);
  padding-bottom: 8px;
}

.read-only-info {
  background: var(--input-bg);
  border-radius: 8px;
  padding: 15px;
}

.info-item {
  margin-bottom: 12px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.info-item:last-child {
  margin-bottom: 0;
}

.info-item label {
  font-weight: 600;
  color: var(--text-secondary);
  font-size: 0.9em;
  min-width: 120px;
}

.info-value {
  color: var(--text-primary);
  font-size: 0.9em;
  text-align: right;
  flex: 1;
}

.form-group {
  margin-bottom: 20px;
}

.form-group label {
  display: block;
  margin-bottom: 8px;
  font-weight: 600;
  color: var(--text-primary);
  font-size: 0.9em;
}

.password-input-container {
  position: relative;
  width: 100%;
}

.password-input-container input {
  width: 100%;
  padding: 12px 45px 12px 16px;
  border: 1px solid var(--border-color);
  border-radius: 8px;
  font-size: 1em;
  transition: border-color 0.3s;
  box-sizing: border-box;
  background: var(--input-bg);
  color: var(--text-primary);
}

.password-input-container input:focus {
  outline: none;
  border-color: var(--primary-color);
  box-shadow: 0 0 0 3px rgba(6, 195, 167, 0.1);
}

.password-input-container input.error {
  border-color: #ef4444;
}

.password-input-container input.error:focus {
  border-color: #ef4444;
  box-shadow: 0 0 0 3px rgba(239, 68, 68, 0.1);
}

.password-toggle {
  position: absolute;
  right: 12px;
  top: 50%;
  transform: translateY(-50%);
  background: none;
  border: none;
  cursor: pointer;
  padding: 4px;
  border-radius: 4px;
  transition: background-color 0.2s;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 30px;
  height: 30px;
  color: var(--text-secondary);
}

.password-toggle:hover {
  background: var(--input-bg);
}

.error-message {
  color: #ef4444;
  font-size: 0.8em;
  margin-top: 5px;
}

.form-actions {
  display: flex;
  gap: 12px;
  justify-content: flex-end;
  margin-top: 24px;
}

.btn-primary,
.btn-secondary {
  padding: 12px 24px;
  border: none;
  border-radius: 8px;
  font-size: 0.9em;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s;
}

.btn-primary {
  background: var(--primary-color);
  color: white;
}

.btn-primary:hover:not(:disabled) {
  background: var(--primary-dark);
  transform: translateY(-2px);
}

.btn-primary:disabled {
  background: var(--text-light);
  cursor: not-allowed;
  transform: none;
}

.btn-secondary {
  background: var(--input-bg);
  color: var(--text-primary);
}

.btn-secondary:hover {
  background: var(--border-color);
}

.modal-content::-webkit-scrollbar {
  width: 6px;
}

.modal-content::-webkit-scrollbar-track {
  background: var(--input-bg);
  border-radius: 3px;
}

.modal-content::-webkit-scrollbar-thumb {
  background: var(--border-color);
  border-radius: 3px;
}

.modal-content::-webkit-scrollbar-thumb:hover {
  background: var(--primary-color);
}

@media (max-width: 768px) {
  .settings-modal {
    width: 95%;
    margin: 20px;
  }
  
  .modal-header {
    padding: 20px 20px 15px;
    flex-direction: column;
    text-align: center;
  }
  
  .modal-avatar {
    margin-right: 0;
    margin-bottom: 15px;
  }
  
  .modal-body {
    padding: 15px 20px 20px;
  }
  
  .info-item {
    flex-direction: column;
    align-items: flex-start;
  }
  
  .info-item label {
    margin-bottom: 4px;
  }
  
  .info-value {
    text-align: left;
  }
  
  .form-actions {
    flex-direction: column;
  }
  
  .btn-primary,
  .btn-secondary {
    width: 100%;
  }
}
</style>