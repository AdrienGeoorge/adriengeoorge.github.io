<template>
  <div :class="[hobby ? 'about-hobby' : 'about-lang-item']">
    <img :src="require(`@/assets/images/emojis/${icon}.webp`)" alt="" :class="[icon === 'beers' ? 'beers-icon' : '']">
    <span>{{name}}</span>
  </div>
</template>

<script>
export default {
  props: ['icon', 'name', 'hobby']
}
</script>
