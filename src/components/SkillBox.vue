<script setup>
/* global defineProps */
defineProps({
  color: { type: String, required: true }
})
</script>

<template>
  <div class="skill-key">
    <span class="skill-key-dot" :style="{ backgroundColor: color }" aria-hidden="true"></span>
    <span class="skill-key-label"><slot></slot></span>
  </div>
</template>
