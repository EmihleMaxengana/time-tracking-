<template>
  <div class="clockin-container">
    <div class="clockin-header">
      <h1 class="page-title">Time Tracking</h1>
      <p class="page-subtitle">Track your work hours and location</p>
    </div>

    <div class="clockin-content">
      <div class="time-display-section">
        <h2 class="hours-title">Hours Worked</h2>
        <h1 class="timer-display">{{ formattedTime }}</h1>
      </div>

      <div class="cards-container">
        <div class="card clockin-card">
          <div class="card-header">
            <h2>Clock In</h2>
            <div class="status-indicator" :class="{ active: isClockedIn }">
              {{ isClockedIn ? '🟢 Clocked In' : '🔴 Clocked Out' }}
            </div>
          </div>
          
          <button 
            class="clock-btn primary" 
            @click="handleClockIn" 
            :disabled="isClockedIn"
            :class="{ disabled: isClockedIn }">
            📥 Clock In
          </button>
          
          <div class="clock-details" v-if="clockInTime">
            <div class="detail-item">
              <span class="detail-icon">🕒</span>
              <span class="detail-label">Clock-In Time:</span>
              <strong>{{ clockInTime }}</strong>
            </div>
            <div class="detail-item" v-if="clockInLocation">
              <span class="detail-icon">📍</span>
              <span class="detail-label">Location:</span>
              <strong>{{ clockInLocation }}</strong>
            </div>
          </div>
        </div>

        <div class="card clockout-card">
          <div class="card-header">
            <h2>Clock Out</h2>
          </div>
          
          <button 
            class="clock-btn secondary" 
            @click="handleClockOut" 
            :disabled="!isClockedIn"
            :class="{ disabled: !isClockedIn }">
            📤 Clock Out
          </button>
          
          <div class="clock-details" v-if="clockOutTime">
            <div class="detail-item">
              <span class="detail-icon">🕒</span>
              <span class="detail-label">Clock-Out Time:</span>
              <strong>{{ clockOutTime }}</strong>
            </div>
            <div class="detail-item" v-if="clockOutLocation">
              <span class="detail-icon">📍</span>
              <span class="detail-label">Location:</span>
              <strong>{{ clockOutLocation }}</strong>
            </div>
            <div class="detail-item" v-if="totalTimeWorked">
              <span class="detail-icon">⏱️</span>
              <span class="detail-label">Total Time Worked:</span>
              <strong class="total-time">{{ totalTimeWorked }}</strong>
            </div>
          </div>
        </div>
      </div>

      <div class="hours-summary">
        <h3>Recent Hours</h3>
        <div class="hours-list">
          <div class="hour-item">
            <span class="date">Today</span>
            <span class="hours">{{ formattedTime }}</span>
          </div>
          <div class="hour-item">
            <span class="date">Yesterday</span>
            <span class="hours">8h 15m</span>
          </div>
          <div class="hour-item">
            <span class="date">Day 20</span>
            <span class="hours">5h 0m</span>
          </div>
          <div class="hour-item">
            <span class="date">Day 30</span>
            <span class="hours">3h 0m</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'ClockInView',
  data() {
    return {
      isClockedIn: false,
      elapsedTime: 0,
      timerInterval: null,
      formattedTime: "00:00:00",
      totalTimeWorked: "",
      clockInTime: "",
      clockOutTime: "",
      clockInLocation: "",
      clockOutLocation: ""
    }
  },
  mounted() {
    // Initialize or restore state if needed
  },
  beforeUnmount() {
    this.stopTimer();
  },
  methods: {
    async getLocation() {
      // Mock location for demonstration
      const latitude = -34.03;
      const longitude = 18.6;
      const locationName = "Imam Haron Road, Lansdowne, Cape Town, South Africa";
      return Promise.resolve(locationName);
    },

    async handleClockIn() {
      if (this.timerInterval || this.isClockedIn) return;

      try {
        const location = await this.getLocation();
        this.clockInLocation = location;
      } catch (error) {
        this.clockInLocation = "Location unavailable";
      }

      const now = new Date();
      this.clockInTime = now.toLocaleString();
      this.clockOutTime = "";
      this.clockOutLocation = "";
      this.totalTimeWorked = "";

      this.startTimer();
      this.isClockedIn = true;
    },

    async handleClockOut() {
      if (!this.isClockedIn) return;

      this.stopTimer();
      
      const now = new Date();
      this.clockOutTime = now.toLocaleString();
      this.totalTimeWorked = this.formatTime(this.elapsedTime);

      try {
        const location = await this.getLocation();
        this.clockOutLocation = location;
      } catch (error) {
        this.clockOutLocation = "Location unavailable";
      }

      this.isClockedIn = false;
    },

    startTimer() {
      if (this.timerInterval) return;
      
      const start = Date.now() - this.elapsedTime * 1000;
      this.timerInterval = setInterval(() => {
        this.elapsedTime = Math.floor((Date.now() - start) / 1000);
        this.formattedTime = this.formatTime(this.elapsedTime);
      }, 1000);
    },

    stopTimer() {
      if (this.timerInterval) {
        clearInterval(this.timerInterval);
        this.timerInterval = null;
      }
    },

    formatTime(seconds) {
      const hrs = String(Math.floor(seconds / 3600)).padStart(2, "0");
      const mins = String(Math.floor((seconds % 3600) / 60)).padStart(2, "0");
      const secs = String(Math.floor(seconds % 60)).padStart(2, "0");
      return `${hrs}:${mins}:${secs}`;
    }
  }
}
</script>

<style scoped>
.clockin-container {
  min-height: calc(100vh - 100px);
  padding: 2rem;
  background: var(--background-color);
  font-family: 'Inter', sans-serif;
}

.clockin-header {
  text-align: center;
  margin-bottom: 2rem;
}

.page-title {
  font-size: 2.5rem;
  font-weight: 700;
  color: var(--text-primary);
  margin-bottom: 0.5rem;
}

.page-subtitle {
  font-size: 1.1rem;
  color: var(--text-secondary);
}

.time-display-section {
  text-align: center;
  margin-bottom: 3rem;
}

.hours-title {
  font-size: 1.5rem;
  color: var(--text-secondary);
  margin-bottom: 1rem;
}

.timer-display {
  font-size: 3.5rem;
  font-weight: 700;
  color: var(--primary-color);
  font-family: 'Courier New', monospace;
  background: rgba(6, 195, 167, 0.1);
  padding: 1rem 2rem;
  border-radius: 12px;
  display: inline-block;
}

.cards-container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  gap: 2rem;
  margin-bottom: 3rem;
  max-width: 1200px;
  margin-left: auto;
  margin-right: auto;
}

.card {
  background: var(--panel-bg);
  border-radius: 16px;
  padding: 2rem;
  box-shadow: var(--shadow);
  border: 1px solid var(--border-color);
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.card:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.15);
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1.5rem;
}

.card-header h2 {
  font-size: 1.5rem;
  font-weight: 600;
  color: var(--text-primary);
  margin: 0;
}

.status-indicator {
  font-size: 0.9rem;
  padding: 0.5rem 1rem;
  border-radius: 20px;
  background: rgba(239, 68, 68, 0.1);
  color: #ef4444;
}

.status-indicator.active {
  background: rgba(34, 197, 94, 0.1);
  color: #22c55e;
}

.clock-btn {
  width: 100%;
  padding: 1rem 2rem;
  border: none;
  border-radius: 12px;
  font-size: 1.1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  margin-bottom: 1.5rem;
}

.clock-btn.primary {
  background: var(--primary-color);
  color: var(--button-text);
}

.clock-btn.primary:hover:not(.disabled) {
  background: var(--primary-dark);
  transform: translateY(-2px);
}

.clock-btn.secondary {
  background: #6b7280;
  color: white;
}

.clock-btn.secondary:hover:not(.disabled) {
  background: #4b5563;
  transform: translateY(-2px);
}

.clock-btn.disabled {
  opacity: 0.5;
  cursor: not-allowed;
  transform: none !important;
}

.clock-details {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.detail-item {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 0.75rem 0;
  border-bottom: 1px solid var(--border-color);
}

.detail-item:last-child {
  border-bottom: none;
}

.detail-icon {
  font-size: 1.2rem;
  width: 24px;
  text-align: center;
}

.detail-label {
  color: var(--text-secondary);
  font-size: 0.9rem;
  min-width: 120px;
}

.detail-item strong {
  color: var(--text-primary);
  margin-left: auto;
}

.total-time {
  color: var(--primary-color) !important;
  font-size: 1.1rem;
}

.hours-summary {
  max-width: 800px;
  margin: 0 auto;
  background: var(--panel-bg);
  border-radius: 16px;
  padding: 2rem;
  box-shadow: var(--shadow);
  border: 1px solid var(--border-color);
}

.hours-summary h3 {
  font-size: 1.5rem;
  font-weight: 600;
  color: var(--text-primary);
  margin-bottom: 1.5rem;
  text-align: center;
}

.hours-list {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.hour-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 8px;
  border: 1px solid var(--border-color);
}

.hour-item .date {
  color: var(--text-primary);
  font-weight: 500;
}

.hour-item .hours {
  color: var(--primary-color);
  font-weight: 600;
  font-family: 'Courier New', monospace;
}

/* Responsive Design */
@media (max-width: 768px) {
  .clockin-container {
    padding: 1rem;
    min-height: calc(100vh - 80px);
  }

  .page-title {
    font-size: 2rem;
  }

  .timer-display {
    font-size: 2.5rem;
    padding: 0.75rem 1.5rem;
  }

  .cards-container {
    grid-template-columns: 1fr;
    gap: 1.5rem;
  }

  .card {
    padding: 1.5rem;
  }

  .card-header {
    flex-direction: column;
    gap: 1rem;
    align-items: flex-start;
  }

  .clock-btn {
    padding: 0.875rem 1.5rem;
    font-size: 1rem;
  }

  .detail-item {
    flex-direction: column;
    align-items: flex-start;
    gap: 0.5rem;
  }

  .detail-item strong {
    margin-left: 0;
  }

  .hours-summary {
    padding: 1.5rem;
  }
}

@media (max-width: 480px) {
  .clockin-container {
    padding: 0.75rem;
  }

  .page-title {
    font-size: 1.75rem;
  }

  .timer-display {
    font-size: 2rem;
    padding: 0.5rem 1rem;
  }

  .cards-container {
    grid-template-columns: 1fr;
  }

  .card {
    padding: 1.25rem;
  }

  .clock-btn {
    padding: 0.75rem 1rem;
  }

  .hours-summary {
    padding: 1.25rem;
  }
}

/* Dark mode adjustments */
.dark-mode .hour-item {
  background: rgba(255, 255, 255, 0.02);
}

.dark-mode .card {
  background: var(--panel-bg);
}

.dark-mode .clock-btn.primary {
  background: var(--primary-color);
  color: var(--button-text);
}

.dark-mode .clock-btn.secondary {
  background: #4b5563;
}
</style>