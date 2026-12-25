<script setup>
import AboutHobby from '../components/AboutHobby.vue'
</script>

<template>
  <div class="section-header">
    <h2>À propos</h2>
    <p>Ce qui m'anime, au travail comme en dehors.</p>
  </div>
  <div class="about-grid">
    <div class="about-portrait">
      <svg class="about-portrait-shape" viewBox="0 0 100 100" preserveAspectRatio="none" aria-hidden="true">
        <path d="M0 57 C12 53 25 51.5 38 52.5 C55 54 75 63 100 73 L100 100 L0 100 Z" fill="#e3c577"/>
      </svg>
      <img src="@/assets/images/me-laptop.webp" alt="Mon memoji derrière son ordinateur" class="about-memoji">
    </div>
    <div class="about-intro">
      <h3>Passionné par l'informatique et les nouvelles technologies depuis l'adolescence.</h3>
      <p>Abonné à l'actualité tech, je passe beaucoup de temps à lire des articles sur les avancées technologiques, avec un faible pour l'IoT et les objets connectés.</p>
      <p>Je conçois et réalise des applications web. Le design m'intéresse grandement, et je travaille beaucoup sur ce point afin de m'améliorer.</p>
      <p>Mes expériences m'ont permis de découvrir la gestion de projets et d'être en charge du pilotage, du développement et du suivi d'un projet from scratch.</p>
      <ul class="about-diplomas">
        <li>Mastère Développement Web &amp; Mobile</li>
        <li>Mastère Architecte Big Data</li>
      </ul>
    </div>
    <div class="about-hobbies">
      <div class="sub-section-title">Mes passe-temps</div>
      <div class="sub-section-description">Ce qui m'occupe en dehors du code.</div>
      <div class="about-hobbies-list">
        <AboutHobby name="Cinéma" icon="popcorn" :hobby="true"></AboutHobby>
        <AboutHobby name="Musique" icon="music" :hobby="true"></AboutHobby>
        <AboutHobby name="Sorties entre amis" icon="beers" :hobby="true"></AboutHobby>
        <AboutHobby name="Sport" icon="sport" :hobby="true"></AboutHobby>
        <AboutHobby name="Voyages" icon="airplane" :hobby="true"></AboutHobby>
        <AboutHobby name="Parcs d'attractions" icon="park" :hobby="true"></AboutHobby>
        <AboutHobby name="Photo" icon="photo" :hobby="true"></AboutHobby>
        <AboutHobby name="Shopping" icon="shopping" :hobby="true"></AboutHobby>
        <AboutHobby name="Jeux vidéo" icon="game" :hobby="true"></AboutHobby>
        <AboutHobby name="Culture" icon="museum" :hobby="true"></AboutHobby>
      </div>
    </div>
    <div class="about-lang">
      <div class="sub-section-title">Mes langues parlées</div>
      <div class="sub-section-description">Des notions, en plus du français.</div>
      <div class="about-lang-list">
        <AboutHobby name="Anglais" icon="flag-UK" :hobby="false"></AboutHobby>
        <AboutHobby name="Espagnol" icon="flag-ES" :hobby="false"></AboutHobby>
        <AboutHobby name="Italien" icon="flag-IT" :hobby="false"></AboutHobby>
      </div>
    </div>
  </div>
</template>
