<script setup>
import { ref, nextTick } from 'vue'

const commands = {
  whoami: [
    'Adrien GEORGE - Développeur Full-Stack, basé à Paris.',
    'Analyste programmeur à la CPAM des Hauts-de-Seine depuis 2019.',
    'Diplômé d\'un Mastère Développement Web & Mobile et d\'un Mastère Architecte Big Data.'
  ],
  stack: [
    'Front  : HTML5, CSS3, JavaScript, Vue.js, Tailwind et Bootstrap',
    'Mobile : React Native',
    'Back   : PHP, Symfony, API Platform, Node.js, GraphQL et Python',
    'BDD    : MariaDB et PostgreSQL',
    'Outils : Git, Docker et Postman'
  ],
  projets: [
    'Triplaning - Voyages entre amis, web et iOS (Vue 3, Symfony 6, React Native)',
    'MERIT      - Outil RH des campagnes salariales, piloté seul (Symfony 5)',
    'Cosplay    - Réseau social mobile en équipe (React Native, Node.js, GraphQL)',
    'Habbox     - Site d\'un jeu vidéo en ligne, refondu deux fois (Symfony 6)'
  ],
  parcours: [
    '2019 → aujourd\'hui  Analyste programmeur - CPAM des Hauts-de-Seine',
    '2018 → 2019         Développeur web - Lycée Gaston Berger (MarieTeam)',
    '2018 → 2019         Développeur web - Be-Ware Informatique (stages et CDD)'
  ],
  loisirs: [
    'cinéma, musique, sorties entre amis, sport, voyages, parcs d\'attractions,',
    'photo, shopping, jeux vidéo et culture.'
  ],
  langues: [
    'Français, avec des notions d\'anglais, d\'espagnol et d\'italien.'
  ],
  contact: [
    { text: 'contact@adriengeorge.fr', href: 'mailto:contact@adriengeorge.fr' },
    { text: 'linkedin.com/in/adrien-george-8ab775184', href: 'https://www.linkedin.com/in/adrien-george-8ab775184/' },
    { text: 'github.com/AdrienGeoorge', href: 'https://github.com/AdrienGeoorge' }
  ],
  help: [
    'Liste des commandes disponibles :',
    'whoami, stack, projets, parcours, loisirs, langues, contact, clear'
  ]
}

const entries = ref([
  { command: 'whoami', output: commands.whoami },
  { command: 'help', output: commands.help }
])
const input = ref('')
const inputEl = ref(null)
const screenEl = ref(null)

const commandHistory = []
let historyIndex = 0

const run = async () => {
  const command = input.value.trim()
  input.value = ''
  if (command) {
    commandHistory.push(command)
  }
  historyIndex = commandHistory.length

  const name = command.toLowerCase()
  if (name === 'clear') {
    entries.value = []
    return
  }

  let output = []
  if (commands[name]) {
    output = commands[name]
  } else if (command) {
    output = [`commande introuvable : ${command}. Tape help pour voir la liste.`]
  }
  entries.value.push({ command, output })

  await nextTick()
  screenEl.value.scrollTop = screenEl.value.scrollHeight
}

const browseHistory = (step) => {
  if (!commandHistory.length) return
  historyIndex = Math.min(Math.max(historyIndex + step, 0), commandHistory.length)
  input.value = commandHistory[historyIndex] || ''
}

const focusInput = () => {
  if (!window.getSelection().toString()) {
    inputEl.value.focus({ preventScroll: true })
  }
}
</script>

<template>
  <div class="terminal" @click="focusInput">
    <div class="terminal-bar">
      <span class="terminal-dot red"></span>
      <span class="terminal-dot yellow"></span>
      <span class="terminal-dot green"></span>
      <span class="terminal-path">adrien@george: ~</span>
    </div>
    <div class="terminal-screen" ref="screenEl" aria-live="polite">
      <div class="terminal-entry" v-for="(entry, index) in entries" :key="index">
        <div><span class="terminal-prompt">~ %</span> {{ entry.command }}</div>
        <div v-for="(line, lineIndex) in entry.output" :key="lineIndex" class="terminal-output">
          <a v-if="line.href" :href="line.href" target="_blank" rel="noopener">{{ line.text }}</a>
          <template v-else>{{ line }}</template>
        </div>
      </div>
    </div>
    <form class="terminal-input" @submit.prevent="run">
      <label for="terminal-command" class="terminal-prompt">~ %</label>
      <input id="terminal-command"
             ref="inputEl"
             v-model="input"
             type="text"
             autocomplete="off"
             autocapitalize="off"
             spellcheck="false"
             placeholder="tape help, puis Entrée"
             aria-label="Commande du terminal"
             @keydown.up.prevent="browseHistory(-1)"
             @keydown.down.prevent="browseHistory(1)">
    </form>
  </div>
</template>
