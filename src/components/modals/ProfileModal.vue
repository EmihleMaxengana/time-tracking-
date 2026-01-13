<template>
  <div class="profile-modal" @click="$emit('close')">
    <div class="modal-content" @click.stop>
      <button class="close-btn" @click="$emit('close')">×</button>
      <div class="modal-header">
        <div class="modal-avatar">{{ userInitials }}</div>
        <div class="modal-header-text">
          <h2>My Details</h2>
          <p>{{ user.position }}</p>
        </div>
      </div>
      <div class="modal-body">
        <div class="info-row">
          <div class="info-label">Name:</div>
          <div class="info-value">{{ user.firstName }}</div>
        </div>
        <div class="info-row">
          <div class="info-label">Surname:</div>
          <div class="info-value">{{ user.lastName }}</div>
        </div>
        <div class="info-row">
          <div class="info-label">Email:</div>
          <div class="info-value">{{ user.email }}</div>
        </div>
        <div class="info-row">
          <div class="info-label">Cell:</div>
          <div class="info-value">{{ user.contactNo }}</div>
        </div>
        <div class="info-row">
          <div class="info-label">Department:</div>
          <div class="info-value">{{ user.department || 'Administration' }}</div>
        </div>
        <div class="info-row">
          <div class="info-label">Position:</div>
          <div class="info-value">{{ user.position }}</div>
        </div>
        <div class="info-row">
          <div class="info-label">Employee ID:</div>
          <div class="info-value">{{ user.employeeId }}</div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'ProfileModal',
  props: {
    user: Object
  },
  computed: {
    userInitials() {
      return (this.user.firstName.charAt(0) + this.user.lastName.charAt(0)).toUpperCase()
    }
  },
  emits: ['close']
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

.modal-content {
  width: 100%;
  max-width: 500px;
  border-radius: 16px;
  background: var(--panel-bg);
  border: 1px solid var(--border-color);
  box-shadow: var(--shadow);
  overflow: hidden;
  animation: modalFadeIn 0.3s ease;
  position: relative;
  max-height: 90vh;
  overflow-y: auto;
}

@keyframes modalFadeIn {
  from { 
    opacity: 0; 
    transform: translateY(-20px) scale(0.95); 
  }
  to { 
    opacity: 1; 
    transform: translateY(0) scale(1); 
  }
}

.modal-header {
  background: linear-gradient(135deg, 
    rgba(46, 178, 138, 0.9) 0%, 
    rgba(36, 138, 108, 0.85) 100%);
  color: white;
  padding: 25px;
  display: flex;
  align-items: center;
  gap: 20px;
  position: sticky;
  top: 0;
  z-index: 1;
}

.modal-avatar {
  width: 80px;
  height: 80px;
  border-radius: 50%;
  background: linear-gradient(135deg, 
    rgba(255, 255, 255, 0.3), 
    rgba(255, 255, 255, 0.15));
  display: flex;
  justify-content: center;
  align-items: center;
  color: white;
  font-size: 28px;
  font-weight: bold;
  flex-shrink: 0;
  font-family: 'Poppins', sans-serif;
  border: 2px solid rgba(255, 255, 255, 0.4);
}

.modal-header-text h2 {
  font-size: 24px;
  margin-bottom: 8px;
  font-family: 'Poppins', sans-serif;
  color: white;
  font-weight: 600;
}

.modal-header-text p {
  font-size: 16px;
  opacity: 0.95;
  margin-bottom: 0;
  font-family: 'Inter', sans-serif;
  color: rgba(255, 255, 255, 0.95);
  font-weight: 500;
}

.modal-body {
  padding: 30px 25px;
  background: var(--panel-bg);
}

.info-row {
  display: flex;
  margin-bottom: 20px;
  padding-bottom: 18px;
  border-bottom: 1px solid var(--border-color);
  align-items: center;
  transition: all 0.2s ease;
}

.info-row:hover {
  border-bottom-color: var(--primary-color);
  transform: translateX(4px);
}

.info-row:last-child {
  margin-bottom: 0;
  border-bottom: none;
}

.info-label {
  width: 140px;
  font-weight: 600;
  color: var(--text-primary);
  font-size: 0.95em;
  font-family: 'Poppins', sans-serif;
  letter-spacing: 0.3px;
}

.info-value {
  flex: 1;
  color: var(--text-primary);
  font-family: 'Inter', sans-serif;
  font-size: 0.95em;
  font-weight: 500;
  padding-left: 10px;
}

.close-btn {
  position: absolute;
  top: 20px;
  right: 20px;
  background: rgba(255, 255, 255, 0.2);
  border: 1px solid rgba(255, 255, 255, 0.3);
  font-size: 22px;
  color: white;
  cursor: pointer;
  width: 40px;
  height: 40px;
  border-radius: 50%;
  display: flex;
  justify-content: center;
  align-items: center;
  transition: all 0.3s;
  z-index: 2;
  font-family: 'Inter', sans-serif;
  font-weight: 300;
}

.close-btn:hover {
  background: rgba(255, 255, 255, 0.3);
  border-color: rgba(255, 255, 255, 0.4);
  transform: scale(1.1);
}

.modal-content::-webkit-scrollbar {
  width: 6px;
}

.modal-content::-webkit-scrollbar-track {
  background: var(--input-bg);
  border-radius: 3px;
}

.modal-content::-webkit-scrollbar-thumb {
  background: var(--primary-color);
  border-radius: 3px;
}

.modal-content::-webkit-scrollbar-thumb:hover {
  background: var(--primary-dark);
}

@media (max-width: 768px) {
  .profile-modal {
    padding: 10px;
  }
  
  .modal-content {
    max-width: 95%;
  }

  .modal-header {
    padding: 20px;
    flex-direction: column;
    text-align: center;
    gap: 15px;
  }

  .modal-avatar {
    width: 70px;
    height: 70px;
    font-size: 24px;
  }

  .modal-body {
    padding: 25px 20px;
  }

  .info-row {
    flex-direction: column;
    align-items: flex-start;
    gap: 8px;
    margin-bottom: 18px;
    padding-bottom: 15px;
  }

  .info-label {
    width: 100%;
    font-size: 0.9em;
  }

  .info-value {
    width: 100%;
    padding-left: 0;
    font-size: 0.92em;
  }
}

@media (max-width: 480px) {
  .modal-header-text h2 {
    font-size: 20px;
  }
  
  .modal-header-text p {
    font-size: 14px;
  }
  
  .info-label, .info-value {
    font-size: 0.9em;
  }
}
</style>