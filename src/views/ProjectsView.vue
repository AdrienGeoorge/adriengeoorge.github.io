<script setup>
import { ref, nextTick } from 'vue'
import ProjectShow from '@/components/ProjectShow'

const openedProject = ref(null)
let lastTrigger = null

const openProject = (id, event) => {
  lastTrigger = event ? event.currentTarget : null
  openedProject.value = id
}

const closeProject = async () => {
  openedProject.value = null
  await nextTick()
  if (lastTrigger) lastTrigger.focus({ preventScroll: true })
}
</script>

<template>
  <div class="content">
    <div class="section-header">
      <h2>Projets</h2>
      <p>Une sélection d'applications web et mobiles, du back au front.</p>
    </div>

    <div class="projects-grid">
      <article class="project-card triplaning">
        <div class="project-card-head">
          <div>
            <div class="project-brand">
              <img src="@/assets/images/projects/triplaning/logo.webp" alt="" class="project-app-icon">
              <h3>Triplaning</h3>
            </div>
            <p class="project-description">Un projet personnel que je conçois et développe seul, de l'API jusqu'à l'app iOS, pour organiser des voyages seul ou entre amis.</p>
            <p class="project-stack">
              <span class="project-stack-label">Web</span> Vue 3 ·
              <span class="project-stack-label">API</span> Symfony 6 ·
              <span class="project-stack-label">iOS</span> React Native
            </p>
          </div>
          <button type="button" class="project-button" @click="openProject('triplaning', $event)">Découvrir le projet</button>
        </div>
        <div class="project-browser">
          <img src="@/assets/images/projects/triplaning/home.webp" alt="Page d'accueil de Triplaning">
        </div>
      </article>

      <article class="project-card cosplay">
        <img src="@/assets/images/projects/cosplay/cosplay-logo.webp" alt="Cosplay" class="project-logo">
        <p class="project-description">Un réseau social mobile, réalisé en équipe pendant mon Mastère.</p>
        <p class="project-stack">React Native · Node.js · GraphQL</p>
        <button type="button" class="project-button" @click="openProject('cosplay', $event)">Découvrir</button>
        <img src="@/assets/images/projects/cosplay/phone.webp" alt="Écran d'un post dans l'application Cosplay" class="project-phone">
      </article>

      <article class="project-card merit">
        <div class="project-logo-area">
          <img src="@/assets/images/projects/merit/merit-logo.svg" alt="MERIT" class="project-logo">
        </div>
        <p class="project-description">L'outil RH qui a remplacé les fichiers Excel.</p>
        <p class="project-stack">Symfony 5 · Bootstrap · Gestion de projet</p>
        <button type="button" class="project-button" @click="openProject('merit', $event)">Y jeter un coup d'œil</button>
      </article>

      <article class="project-card habbox">
        <div class="project-logo-area">
          <img src="@/assets/images/projects/habbox/habbox-logo.gif" alt="Habbox" class="project-logo">
        </div>
        <p class="project-description">Le site d'un jeu vidéo en ligne, refondu deux fois.</p>
        <p class="project-stack">Symfony 6 · UI/UX</p>
        <button type="button" class="project-button" @click="openProject('habbox', $event)">Explorer</button>
      </article>
    </div>

    <Teleport to="body">
      <transition name="zoom" mode="out-in">
        <ProjectShow v-if="openedProject === 'triplaning'"
                     key="triplaning"
                     id="triplaning"
                     title="Une application web et iOS"
                     subtitle="Un projet personnel que je conçois et développe seul."
                     :logo="require('@/assets/images/projects/triplaning/logo.webp')"
                     logo-alt="Triplaning"
                     :tags="['Vue 3', 'Symfony 6', 'API Platform', 'React Native']"
                     :links="[
                       { url: 'https://triplaning.com', label: 'Voir le site' },
                       { url: 'https://testflight.apple.com/join/BURD2UdQ', label: 'Tester la bêta iOS', secondary: true }
                     ]"
                     :next="{ id: 'cosplay', name: 'Cosplay' }"
                     @close="closeProject"
                     @next="openedProject = $event">
          <template #description>
            <p>Triplaning permet de préparer un voyage seul ou entre amis : itinéraire jour par jour, documents, sondages et dépenses partagées.</p>
            <p>Je réalise tout de bout en bout : l'API sous Symfony 6 et API Platform, le site web en Vue 3, puis l'application iOS en React Native.</p>
          </template>
          <div class="show-gallery triplaning-gallery">
            <div class="show-tile t1">
              <img src="@/assets/images/projects/triplaning/trip.webp" alt="Aperçu d'un voyage : budget, checklist et météo" class="show-shot">
            </div>
            <div class="show-tile t2">
              <img src="@/assets/images/projects/triplaning/dashboard.webp" alt="Liste des voyages" class="show-shot">
            </div>
            <div class="show-tile t3">
              <img src="@/assets/images/projects/triplaning/stats.webp" alt="Bilan des voyages : dépenses, jours et pays visités" class="show-shot">
            </div>
            <div class="show-tile t4">
              <img src="@/assets/images/projects/triplaning/planning.webp" alt="Planning d'un voyage au Japon" class="show-shot">
            </div>
          </div>
          <div class="show-gallery phones-gallery triplaning-phones">
            <div class="show-tile">
              <img src="@/assets/images/projects/triplaning/ios-voyages.webp" alt="Liste des voyages dans l'app iOS" class="show-phone">
            </div>
            <div class="show-tile">
              <img src="@/assets/images/projects/triplaning/ios-voyage.webp" alt="Dashboard d'un voyage dans l'app iOS" class="show-phone">
            </div>
            <div class="show-tile">
              <img src="@/assets/images/projects/triplaning/ios-planning.webp" alt="Planning d'une journée dans l'app iOS" class="show-phone">
            </div>
            <div class="show-tile">
              <img src="@/assets/images/projects/triplaning/ios-budget.webp" alt="Budget d'un voyage dans l'app iOS" class="show-phone">
            </div>
            <div class="show-tile">
              <img src="@/assets/images/projects/triplaning/ios-outils.webp" alt="Outils du voyage dans l'app iOS" class="show-phone">
            </div>
            <div class="show-tile">
              <img src="@/assets/images/projects/triplaning/ios-bilan.webp" alt="Bilan des voyages dans l'app iOS" class="show-phone">
            </div>
          </div>
        </ProjectShow>

        <ProjectShow v-else-if="openedProject === 'cosplay'"
                     key="cosplay"
                     id="cosplay"
                     title="Une application mobile"
                     subtitle="Un projet scolaire réalisé en groupe lors de mon Mastère Développement Web & Mobile."
                     :logo="require('@/assets/images/projects/cosplay/cosplay-logo.webp')"
                     logo-alt="Cosplay"
                     :tags="['React Native', 'Node.js', 'GraphQL']"
                     :links="[{ url: 'https://github.com/ProjectSocialCosplay', label: 'Accéder au repository GitHub' }]"
                     :next="{ id: 'merit', name: 'Merit' }"
                     @close="closeProject"
                     @next="openedProject = $event">
          <template #description>
            <p>Pour ce projet développé en équipe, nous devions réaliser un réseau social sous la forme d'une application mobile.</p>
            <p>Le front-end tourne sous React Native, le back-end sous Node.js avec une API GraphQL.</p>
          </template>
          <div class="show-gallery cosplay-gallery">
            <div class="show-tile">
              <img src="@/assets/images/projects/cosplay/phone-1.webp" alt="Écran d'inscription de l'application" class="show-phone">
            </div>
            <div class="show-tile">
              <img src="@/assets/images/projects/cosplay/phone-2.webp" alt="Écran de profil de l'application" class="show-phone">
            </div>
            <div class="show-tile">
              <img src="@/assets/images/projects/cosplay/phone.webp" alt="Écran d'un post de l'application" class="show-phone">
            </div>
          </div>
        </ProjectShow>

        <ProjectShow v-else-if="openedProject === 'merit'"
                     key="merit"
                     id="merit"
                     title="Un outil pour les ressources humaines"
                     subtitle="Un outil interne que j'ai développé seul pendant mon alternance à la CPAM des Hauts-de-Seine."
                     :logo="require('@/assets/images/projects/merit/merit-logo.svg')"
                     logo-alt="MERIT"
                     :tags="['Symfony 5', 'Bootstrap', 'Gestion de projet']"
                     :next="{ id: 'habbox', name: 'Habbox' }"
                     @close="closeProject"
                     @next="openedProject = $event">
          <template #description>
            <p>Cet outil a pour but de simplifier les campagnes salariales internes de l'entreprise.</p>
            <p>Avant ce projet, les propositions de mesures salariales passaient par un fichier Excel envoyé de mail en mail entre les responsables et les directeurs, et la RH devait ensuite tout consolider à la main.</p>
            <p>Je suis l'unique développeur du projet et il n'y a pas de chef de projet : je gère directement la relation avec la MOA. Réunions, traitement des demandes d'évolution, PV de validation des versions... je pilote le projet de bout en bout.</p>
          </template>
          <div class="show-gallery merit-gallery">
            <div class="show-tile t1">
              <img src="@/assets/images/projects/merit/gallery/1.webp" alt="Accueil de l'outil MERIT" class="show-shot">
            </div>
            <div class="show-tile t2">
              <img src="@/assets/images/projects/merit/gallery/2.webp" alt="Recherche avancée des agents" class="show-shot">
            </div>
            <div class="show-tile t3">
              <img src="@/assets/images/projects/merit/gallery/4.webp" alt="Configuration d'une campagne" class="show-shot">
            </div>
            <div class="show-tile t4">
              <img src="@/assets/images/projects/merit/gallery/3.webp" alt="Bilan d'une campagne" class="show-shot">
            </div>
          </div>
        </ProjectShow>

        <ProjectShow v-else-if="openedProject === 'habbox'"
                     key="habbox"
                     id="habbox"
                     title="Le site web d'un jeu vidéo"
                     subtitle="Un projet personnel qui m'a permis de m'améliorer en UI/UX."
                     :logo="require('@/assets/images/projects/habbox/habbox-logo.gif')"
                     logo-alt="Habbox"
                     :tags="['Symfony 6', 'UI/UX']"
                     note="Repository en privé pour éviter les vols."
                     :next="{ id: 'triplaning', name: 'Triplaning' }"
                     :grouped="false"
                     @close="closeProject"
                     @next="openedProject = $event">
          <template #description>
            <p>Ce jeu vidéo a ouvert ses portes en 2016 et accueille chaque jour plusieurs joueurs passionnés par la construction d'appartements.</p>
            <p>C'est en 2021 que l'on m'a contacté pour refondre totalement le design du site, qui commençait à se faire vieux, et y ajouter quelques fonctionnalités.</p>
            <p>En 2023, dans l'optique de proposer une v4, j'ai refondu le site complètement pour le moderniser, aussi bien côté back (Symfony 6) que côté front (refonte du design).</p>
          </template>
          <section class="show-version">
            <h3>Version 4.0.0 <small>2024</small></h3>
            <div class="show-gallery habbox-v4">
              <div class="show-tile t1">
                <img src="@/assets/images/projects/habbox/gallery/v4-1.webp" alt="Page de connexion de la version 4" class="show-shot">
              </div>
              <div class="show-tile t2">
                <img src="@/assets/images/projects/habbox/gallery/v4-2.webp" alt="Classements de la version 4" class="show-shot">
              </div>
              <div class="show-tile t3">
                <img src="@/assets/images/projects/habbox/gallery/v4-4.webp" alt="Profil d'un joueur dans la version 4" class="show-shot">
              </div>
              <div class="show-tile t4">
                <img src="@/assets/images/projects/habbox/gallery/v4-3.webp" alt="Page du VIP Club de la version 4" class="show-shot">
              </div>
            </div>
          </section>
          <section class="show-version">
            <h3>Version 3.1.1 <small>2023</small></h3>
            <div class="show-gallery habbox-v3">
              <div class="show-tile t1">
                <img src="@/assets/images/projects/habbox/gallery/v3-2.webp" alt="Classements de la version 3" class="show-shot">
              </div>
              <div class="show-tile t2">
                <img src="@/assets/images/projects/habbox/gallery/v3-1.webp" alt="Page de connexion de la version 3" class="show-shot">
              </div>
              <div class="show-tile t3">
                <img src="@/assets/images/projects/habbox/gallery/v3-4.webp" alt="Profil d'un joueur dans la version 3" class="show-shot">
              </div>
            </div>
          </section>
        </ProjectShow>
      </transition>
    </Teleport>
  </div>
</template>
