<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'

// eslint-disable-next-line no-undef
const props = defineProps({
  id: { type: String, required: true },
  title: { type: String, required: true },
  subtitle: { type: String, required: true },
  logo: { type: String, required: true },
  logoAlt: { type: String, required: true },
  tags: { type: Array, default: () => [] },
  link: { type: Object, default: null },
  note: { type: String, default: null },
  next: { type: Object, required: true },
  grouped: { type: Boolean, default: true }
})

// eslint-disable-next-line no-undef
const emit = defineEmits(['close', 'next'])

const closeButton = ref(null)
const logoSrc = props.logo + '?v=' + Date.now()

const onKeydown = (event) => {
  if (event.key === 'Escape') emit('close')
}

onMounted(() => {
  document.body.style.overflow = 'hidden'
  window.addEventListener('keydown', onKeydown)
  closeButton.value.focus({ preventScroll: true })
})

onBeforeUnmount(() => {
  document.body.style.overflow = ''
  window.removeEventListener('keydown', onKeydown)
})
</script>

<template>
  <div class="project-show" :class="'is-' + id" role="dialog" aria-modal="true" :aria-labelledby="id + '-title'">
    <button ref="closeButton" type="button" class="project-show-close" aria-label="Fermer" @click="emit('close')">
      <svg viewBox="0 0 16 16" width="16" height="16" aria-hidden="true">
        <path d="M4 4l8 8M12 4l-8 8" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round"/>
      </svg>
    </button>

    <div class="project-show-content" :class="{ grouped }">
      <header class="project-show-header">
        <div class="project-show-logo">
          <img :src="logoSrc" :alt="logoAlt">
        </div>
        <div class="project-show-text">
          <h2 :id="id + '-title'">{{ title }}</h2>
          <p class="project-show-subtitle">{{ subtitle }}</p>
          <div class="project-show-description">
            <slot name="description"></slot>
          </div>
          <ul v-if="tags.length" class="project-show-tags">
            <li v-for="tag in tags" :key="tag">{{ tag }}</li>
          </ul>
          <a v-if="link" :href="link.url" target="_blank" rel="noopener" class="project-show-link">
            {{ link.label }}
            <svg viewBox="0 0 16 16" width="12" height="12" aria-hidden="true">
              <path d="M4 12 12 4M5.5 4H12v6.5" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"/>
            </svg>
          </a>
          <p v-if="note" class="project-show-note">{{ note }}</p>
        </div>
      </header>

      <slot></slot>

      <button type="button" class="project-show-next" :class="'next-' + next.id" @click="emit('next', next.id)">
        <span class="project-show-next-text">
          <span class="project-show-next-label">Projet suivant</span>
          <span class="project-show-next-name">{{ next.name }}</span>
        </span>
        <svg viewBox="0 0 16 16" width="24" height="24" aria-hidden="true">
          <path d="M4 12 12 4M5.5 4H12v6.5" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
      </button>
    </div>
  </div>
</template>
