<script setup>
import JobBox from '../components/JobBox.vue'
import SkillBox from '../components/SkillBox.vue'
</script>

<template>
  <div class="section-header">
    <h2>Parcours</h2>
    <p>De mon premier stage en 2018 à mon poste actuel à la CPAM.</p>
  </div>
  <div class="career-grid">
    <div class="hero">
      <svg class="hero-arcs" viewBox="0 0 200 200" aria-hidden="true">
        <circle cx="200" cy="0" r="30" fill="#aa6976"/>
        <circle cx="200" cy="0" r="66" fill="none" stroke="#e1af90" stroke-width="22"/>
        <circle cx="200" cy="0" r="106" fill="none" stroke="rgba(255, 255, 255, .1)" stroke-width="22"/>
        <circle cx="200" cy="0" r="145" fill="none" stroke="rgba(255, 255, 255, .07)" stroke-width="20"/>
      </svg>

      <div class="hero-content">
        <div class="hero-since">Depuis septembre 2019</div>
        <h2>Analyste<br>programmeur</h2>
        <p class="hero-company">CPAM des Hauts-de-Seine, Nanterre (92)</p>
        <p class="hero-description">
          Trois ans d'alternance qui ont débouché sur un CDI.<br>
          Je développe seul l'outil RH MERIT et je fais évoluer, en équipe, une application nationale et d'autres outils internes.
        </p>
      </div>
    </div>
    <div class="skills">
      <div class="sub-section-title">Mes domaines de compétences</div>
      <div class="sub-section-description">Les langages et outils avec lesquels je travaille.</div>
      <div class="skills-grid">
        <SkillBox color="#db4b24">HTML5</SkillBox>
        <SkillBox color="#3595d0">CSS3</SkillBox>
        <SkillBox color="#e8d44e">JavaScript</SkillBox>
        <SkillBox color="#42b883">Vue.js</SkillBox>
        <SkillBox color="#61dafb">React Native</SkillBox>
        <SkillBox color="#38bdf8">Tailwind</SkillBox>
        <SkillBox color="#7952b3">Bootstrap</SkillBox>
        <SkillBox color="#8892c0">PHP</SkillBox>
        <SkillBox color="#6b6b70">Symfony</SkillBox>
        <SkillBox color="#38a9b4">API Platform</SkillBox>
        <SkillBox color="#5fa04e">Node.js</SkillBox>
        <SkillBox color="#e10098">GraphQL</SkillBox>
        <SkillBox color="#f6c83d">Python</SkillBox>
        <SkillBox color="#a88455">MariaDB</SkillBox>
        <SkillBox color="#336791">PostgreSQL</SkillBox>
        <SkillBox color="#e84f32">Git</SkillBox>
        <SkillBox color="#2491e6">Docker</SkillBox>
        <SkillBox color="#ef5b25">Postman</SkillBox>
      </div>
    </div>
    <div class="job-missions">
      <div class="sub-section-title">Mes missions à la CPAM</div>
      <div class="sub-section-description">Ce que je fais au quotidien depuis 2019.</div>
      <ul class="job-missions-list">
        <li class="job-mission">
          <span class="job-mission-label">MERIT</span>
          <div class="job-mission-body">
            <p>L'outil RH des campagnes salariales, utilisé depuis 2022 par 2 caisses, et 3 autres sont intéressées pour 2027. Je suis l'unique développeur et il n'y a pas de chef de projet : je gère directement la relation avec la MOA.</p>
            <ul class="job-mission-tags">
              <li>Réunions MOA</li>
              <li>Demandes d'évolution</li>
              <li>PV de validation</li>
              <li>Sécurité</li>
            </ul>
          </div>
        </li>
        <li class="job-mission">
          <span class="job-mission-label">App nationale</span>
          <div class="job-mission-body">
            <p>L'application de recouvrement et de suivi des créances, déployée dans tous les départements, outre-mer compris.</p>
            <p>Dans une équipe d'une dizaine de personnes, je développe de nouvelles fonctionnalités, assure la maintenance et participe à sa refonte complète.</p>
            <ul class="job-mission-tags">
              <li>Symfony 7</li>
              <li>PHP 8</li>
              <li>CI/CD</li>
              <li>Tests unitaires</li>
              <li>Clean code et refactorisation</li>
            </ul>
          </div>
        </li>
        <li class="job-mission">
          <span class="job-mission-label">Outils internes</span>
          <div class="job-mission-body">
            <p>La maintenance évolutive de divers outils locaux, utilisés en interne.</p>
          </div>
        </li>
      </ul>
    </div>
    <JobBox>
      <template #title>Développeur web</template>
      <template #company>Lycée Gaston Berger - MarieTeam, Lille (59)</template>
      <template #date>Septembre 2018 - Mai 2019</template>
      <template #tasks>
        <p class="job-context">Projet en milieu scolaire : MarieTeam est une application de réservation de traversées maritimes, avec une administration permettant la gestion des traversées et la validation des réservations.</p>
        <p>Site web et client lourd</p>
        <p>Rédaction de documents techniques</p>
      </template>
    </JobBox>
    <JobBox>
      <template #title>Développeur web</template>
      <template #company>Be-Ware Informatique, Saint-Quentin (02)</template>
      <template #date>Mai 2018 - Février 2019</template>
      <template #tasks>
        <p class="job-period"><span>Mai – Juin 2018</span>Premier stage : découverte de Symfony et création de bundles</p>
        <p class="job-period"><span>Juillet – Août 2018</span>CDD pour un contrat d'été</p>
        <p class="job-period"><span>Janvier – Février 2019</span>Stage de validation du BTS SIO</p>
      </template>
    </JobBox>
  </div>
</template>
