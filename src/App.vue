<template>
  <div id="app">
    <CurrencyConverter />
  </div>
</template>

<script>
import CurrencyConverter from './components/CurrencyConverter.vue'

export default {
  name: 'App',
  components: {
    CurrencyConverter
  }
}
</script>

<style>
:root {
  --color-primary: #42b983;
  --color-primary-dark: #35a372;
  --color-bg-gradient-start: #667eea;
  --color-bg-gradient-end: #764ba2;
  --color-text-dark: #2c3e50;
  --color-text-light: #ffffff;
  --color-text-muted: #666666;
  --color-text-subtle: #999999;
  --color-border: #e0e0e0;
  --color-bg-card: #ffffff;
  --color-bg-result: #f8f9fa;
  --color-error-bg: #ffeeee;
  --color-error-text: #cc3333;
  --color-error-border: #ffcccc;
  --color-disabled: #cccccc;
  --shadow-card: 0 4px 15px rgba(0, 0, 0, 0.15);
  --radius-card: 12px;
  --radius-input: 8px;
  --font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, 'Noto Sans TC', sans-serif;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

body {
  background: linear-gradient(135deg, var(--color-bg-gradient-start) 0%, var(--color-bg-gradient-end) 100%);
  min-height: 100vh;
  font-family: var(--font-family);
}

#app {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  padding: 40px 20px;
  min-height: 100vh;
}
</style>
