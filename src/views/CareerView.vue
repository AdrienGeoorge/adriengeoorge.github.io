<script setup>
import CarrerLine from '../components/CarrerLine.vue'
import SkillBox from '../components/SkillBox.vue'
</script>

<template>
  <div class="content">
    <div class="section-header">
      <h2>Parcours</h2>
      <p>De mon premier stage en 2018 à mon poste actuel à la CPAM.</p>
    </div>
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
          Trois ans d’alternance qui ont débouché sur un CDI.<br>
          Développement de deux nouvelles applications et maintenance évolutive d’une application nationale.
        </p>
      </div>
    </div>
    <div class="skills">
      <div class="title">Mes domaines de compétences</div>
      <div class="description">Les langages et outils avec lesquels je travaille.</div>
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
    <div class="box career">
      <div class="box-content">
        <div class="title">Mon parcours professionnel</div>
        <div class="description">Pour vous donner un historique...</div>

        <div class="career-lines">
          <CarrerLine :image="require('@/assets/images/companies/cpam.png')">
            <template #title>Analyste programmeur</template>
            <template #company>CPAM des Hauts-de-Seine, Nanterre (92)</template>
            <template #date>Septembre 2019 - Aujourd'hui</template>
            - Expérience en alternance durant 3 ans qui a débouchée sur un CDI<br>
            - Développement de deux nouvelles applications et maintenance évolutive d'une application nationale
          </CarrerLine>

          <CarrerLine :image="require('@/assets/images/companies/gaston-berger.png')">
            <template #title>Développeur web</template>
            <template #company>Lycée Gaston Berger - MarieTeam, Lille (59)</template>
            <template #date>Septembre 2018 - Mai 2019</template>
            - Expérience en milieu scolaire<br>
            - Elaboration de documents techniques<br>
            - Développement d'un site web ainsi que d'un client lourd
          </CarrerLine>

          <CarrerLine :image="require('@/assets/images/companies/beware.png')">
            <template #title>Développeur web</template>
            <template #company>Be-Ware Informatique, Saint-Quentin (02)</template>
            <template #date>Janvier - Février 2019</template>
            - Stage de validation du diplôme de BTS SIO<br>
            - Continuité des travaux commencés lors de mes précédents stages
          </CarrerLine>

          <CarrerLine :image="require('@/assets/images/companies/beware.png')">
            <template #title>Développeur web</template>
            <template #company>Be-Ware Informatique, Saint-Quentin (02)</template>
            <template #date>Juillet - Août 2018</template>
            - Première expérience en CDD pour un contrat d'été
          </CarrerLine>

          <CarrerLine :image="require('@/assets/images/companies/beware.png')">
            <template #title>Développeur web</template>
            <template #company>Be-Ware Informatique, Saint-Quentin (02)</template>
            <template #date>Mai - Juin 2018</template>
            - Premier stage dans le domaine du développement<br>
            - Découverte du framework Symfony et développement de bundles applicatifs
          </CarrerLine>
        </div>
      </div>
    </div>
  </div>
</template>
