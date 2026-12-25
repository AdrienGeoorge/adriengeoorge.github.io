<script setup>
import TerminalBox from '../components/TerminalBox.vue'
import MapBox from '../components/MapBox.vue'
import SocialBox from '../components/SocialBox.vue'

const cvUrl = process.env.BASE_URL + 'cv.pdf'
</script>

<template>
  <div class="home">
    <div class="hero">
      <svg class="hero-shapes" viewBox="0 0 1220 610" preserveAspectRatio="xMinYMid slice" aria-hidden="true">
        <path d="M790 0 C700 90 690 200 700 300 C710 400 640 470 540 610 L1220 610 L1220 0 Z" fill="#e8ae8f"/>
        <path d="M990 0 C980 90 1040 160 1110 170 C1160 178 1200 172 1220 165 L1220 0 Z" fill="#e1734f"/>
        <path d="M560 610 C600 520 680 470 760 480 C840 490 900 440 980 400 C1080 350 1170 370 1220 420 L1220 610 Z" fill="#b46a78"/>
        <path d="M950 610 C960 560 1010 520 1070 530 C1130 540 1180 520 1220 500 L1220 610 Z" fill="#6f5a7b"/>
      </svg>
      <svg class="hero-shapes-mobile" viewBox="0 0 400 320" preserveAspectRatio="none" aria-hidden="true">
        <path d="M0 70 C90 85 170 60 250 35 C320 14 370 6 400 0 L400 320 L0 320 Z" fill="#e8ae8f"/>
        <path d="M0 270 C110 250 250 265 400 235 L400 320 L0 320 Z" fill="#b46a78"/>
      </svg>
      <img class="hero-memoji" src="@/assets/images/me.webp" alt="">

      <div class="hero-content">
        <h1>Hey,<br>moi c'est<br>Adrien.</h1>
        <p>Développeur Full-Stack, passionné par les nouvelles technologies et notamment l'IoT.</p>
        <div class="hero-buttons">
          <a href="#projets" class="hero-button primary">Découvrir mes projets</a>
          <a :href="cvUrl" class="hero-button secondary" download>
            Télécharger mon CV
            <svg viewBox="0 0 16 16" width="16" height="16" aria-hidden="true">
              <path d="M8 2v8m0 0-3.5-3.5M8 10l3.5-3.5M3 13.5h10" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
            </svg>
          </a>
        </div>
      </div>
    </div>

    <TerminalBox/>

    <div class="home-side">
      <MapBox/>
      <div class="home-socials">
        <SocialBox class="git" url="https://github.com/AdrienGeoorge" subtitle="@AdrienGeoorge">GitHub</SocialBox>
        <SocialBox class="linkedin" url="https://www.linkedin.com/in/adrien-george-8ab775184/" subtitle="Adrien George">LinkedIn</SocialBox>
      </div>
    </div>
  </div>
</template>
