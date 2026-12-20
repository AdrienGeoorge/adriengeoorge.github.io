<template>
  <a :href="url" target="_blank" rel="noopener" class="social-card">
    <span class="social-card-text">
      <span class="social-card-title"><slot></slot></span>
      <span class="social-card-subtitle">{{ subtitle }}</span>
    </span>
    <svg class="social-card-arrow" viewBox="0 0 16 16" width="18" height="18" aria-hidden="true">
      <path d="M4 12 12 4M5.5 4H12v6.5" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"/>
    </svg>
  </a>
</template>

<script>
export default {
  props: ['url', 'subtitle']
}
</script>
