<template>
  <div id="app" :class="themeClass">
    <router-view />
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      isDarkMode: false
    }
  },
  computed: {
    themeClass() {
      return this.isDarkMode ? 'dark-theme' : 'light-theme';
    }
  },
  mounted() {

    const savedTheme = localStorage.getItem('darkMode');
    if (savedTheme !== null) {
      this.isDarkMode = savedTheme === 'true';
    } else {
      this.isDarkMode = false;
    }
    
    // Set initial theme
    this.updateTheme();
  },
  methods: {
    updateTheme() {
      if (this.isDarkMode) {
        document.documentElement.setAttribute('data-theme', 'dark');
      } else {
        document.documentElement.setAttribute('data-theme', 'light');
      }
    },
    toggleDarkMode() {
      this.isDarkMode = !this.isDarkMode;
      this.updateTheme();
      localStorage.setItem('darkMode', this.isDarkMode);
    }
  },
  provide() {
    return {
      isDarkMode: this.isDarkMode,
      toggleDarkMode: this.toggleDarkMode
    }
  }
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

:root {
  --primary-color: #06C3A7;
  --primary-dark: #05a892;
  --primary-light: #07d4b8;
  --header-bg: #243238;
  --background-color: #ffffff;
  --panel-bg: #ffffff;
  --text-primary: #1a1a1a;
  --text-secondary: #666666;
  --text-light: #888888;
  --button-text: #ffffff;
  --input-bg: #ffffff;
  --border-color: #e0e0e0;
  --shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  --accent-color: #06C3A7;
  --bg-color: #ffffff;
}

[data-theme="light"] {
  --header-bg: #2EB28A; 
  --background-color: #f8f9fa;
  --panel-bg: #ffffff;
  --text-primary: #1a1a1a;
  --text-secondary: #666666;
  --text-light: #888888;
  --button-text: #ffffff;
  --input-bg: #ffffff;
  --border-color: #e0e0e0;
  --shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  --accent-color: #06C3A7;
  --bg-color: #ffffff;
}

[data-theme="dark"] {
  --header-bg: #243238;
  --background-color: #1F292E;
  --panel-bg: #243238;
  --text-primary: #EBFFFD;
  --text-secondary: #C8D5D4;
  --text-light: #A8B8B7;
  --button-text: #EBFFFD;
  --input-bg: #2C3B41;
  --border-color: rgba(235, 255, 253, 0.2);
  --shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
  --accent-color: #06C3A7;
  --bg-color: #1F292E;
}

#app {
  font-family: 'Inter', sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  background-color: var(--background-color);
  color: var(--text-primary);
  transition: background-color 0.3s ease, color 0.3s ease;
  min-height: 100vh;
}

body {
  background-color: var(--background-color);
  color: var(--text-primary);
  transition: background-color 0.3s ease, color 0.3s ease;
  margin: 0;
  padding: 0;
}
</style>
