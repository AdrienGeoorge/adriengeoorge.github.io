<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'
import HomeView from '@/views/HomeView.vue'
import ProjectsView from '@/views/ProjectsView.vue'
import CareerView from '@/views/CareerView.vue'
import AboutView from '@/views/AboutView.vue'
import Footer from '@/components/Footer.vue'

const sections = ['accueil', 'projets', 'parcours', 'a-propos']
const activeSection = ref(sections[0])

let ticking = false

const updateActiveSection = () => {
  ticking = false
  const atBottom = window.innerHeight + window.scrollY >= document.documentElement.scrollHeight - 2
  if (atBottom) {
    activeSection.value = sections[sections.length - 1]
    return
  }
  let current = sections[0]
  for (const id of sections) {
    const section = document.getElementById(id)
    if (section && section.getBoundingClientRect().top <= window.innerHeight * 0.4) {
      current = id
    }
  }
  activeSection.value = current
}

const onScroll = () => {
  if (!ticking) {
    ticking = true
    window.requestAnimationFrame(updateActiveSection)
  }
}

onMounted(() => {
  window.addEventListener('scroll', onScroll, { passive: true })
  window.addEventListener('resize', onScroll)
  updateActiveSection()
})

onBeforeUnmount(() => {
  window.removeEventListener('scroll', onScroll)
  window.removeEventListener('resize', onScroll)
})
</script>

<template>
  <div class="main">
    <nav>
      <a href="#accueil" title="Accueil" :class="{ active: activeSection === 'accueil' }">
        <img src="@/assets/images/emojis/house.webp" alt="Accueil" class="emoji-icon">
        <span>Accueil</span>
      </a>
      <a href="#projets" title="Mes projets" :class="{ active: activeSection === 'projets' }">
        <img src="@/assets/images/emojis/computer.webp" alt="Mes projets" class="emoji-icon">
        <span>Projets</span>
      </a>
      <a href="#parcours" title="Mon parcours" :class="{ active: activeSection === 'parcours' }">
        <img src="@/assets/images/emojis/books.webp" alt="Mon parcours" class="emoji-icon">
        <span>Parcours</span>
      </a>
      <a href="#a-propos" title="A propos de moi" :class="{ active: activeSection === 'a-propos' }">
        <img src="@/assets/images/me-small.webp" alt="A propos de moi" class="me-small">
        <span>À propos</span>
      </a>
    </nav>
    <section id="accueil">
      <HomeView/>
    </section>
    <section id="projets">
      <ProjectsView/>
    </section>
    <section id="parcours">
      <CareerView/>
    </section>
    <section id="a-propos">
      <AboutView/>
    </section>
    <Footer/>
  </div>
</template>

<style src="@/assets/base.scss" lang="scss"></style>
