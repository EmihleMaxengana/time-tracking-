<template>
  <div class="modal-overlay" @click="$emit('close')">
    <div class="modal-content logout-modal" @click.stop>
      <div class="modal-icon">🚪</div>
      <h2 class="modal-title">Logout</h2>
      <p class="modal-message">Are you sure you want to logout?</p>
      <div class="modal-actions">
        <button class="btn-secondary" @click="$emit('close')">Cancel</button>
        <button class="btn-primary logout-btn" @click="confirmLogout">Logout</button>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'LogoutModal',
  methods: {
    confirmLogout() {
      this.$emit('confirm-logout');
      this.$emit('close');
    }
  },
  emits: ['close', 'confirm-logout']
}
</script>

<style scoped>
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
  backdrop-filter: blur(4px);
}

.logout-modal {
  width: 90%;
  max-width: 400px;
  background: var(--panel-bg);
  border-radius: 16px;
  padding: 30px;
  text-align: center;
  box-shadow: var(--shadow);
  border: 1px solid var(--border-color);
  animation: modalSlideIn 0.3s ease;
}

@keyframes modalSlideIn {
  from {
    opacity: 0;
    transform: translateY(-30px) scale(0.9);
  }
  to {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}

.modal-icon {
  font-size: 3em;
  margin-bottom: 20px;
}

.modal-title {
  font-size: 1.5em;
  font-weight: 600;
  margin-bottom: 10px;
  color: var(--text-primary);
  font-family: 'Poppins', sans-serif;
}

.modal-message {
  color: var(--text-secondary);
  margin-bottom: 30px;
  line-height: 1.5;
  font-size: 0.95em;
}

.modal-actions {
  display: flex;
  gap: 12px;
  justify-content: center;
}

.btn-secondary, .btn-primary {
  padding: 12px 24px;
  border: none;
  border-radius: 8px;
  font-size: 0.9em;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  min-width: 100px;
}

.btn-secondary {
  background: var(--input-bg);
  color: var(--text-primary);
}

.btn-secondary:hover {
  background: var(--border-color);
  transform: translateY(-2px);
}

.btn-primary {
  background: var(--primary-color);
  color: white;
}

.btn-primary:hover {
  background: var(--primary-dark);
  transform: translateY(-2px);
}

.logout-btn {
  background: #ef4444;
}

.logout-btn:hover {
  background: #dc2626;
}

@media (max-width: 480px) {
  .logout-modal {
    padding: 25px 20px;
    margin: 20px;
  }
  
  .modal-actions {
    flex-direction: column;
  }
  
  .btn-secondary, .btn-primary {
    width: 100%;
  }
}
</style>