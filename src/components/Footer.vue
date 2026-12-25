<script setup>
const cvUrl = process.env.BASE_URL + 'cv.pdf'
</script>

<template>
  <footer>
    <div class="section-header">
      <h2>Envie d'échanger ?</h2>
      <p>Par email, sur LinkedIn, ou en commençant par mon CV.</p>
    </div>
    <div class="footer-links">
      <a :href="cvUrl" class="footer-link primary" download>
        Télécharger mon CV
        <svg viewBox="0 0 16 16" width="16" height="16" aria-hidden="true">
          <path d="M8 2v8m0 0-3.5-3.5M8 10l3.5-3.5M3 13.5h10" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
      </a>
      <a href="mailto:contact@adriengeorge.fr" class="footer-link">contact@adriengeorge.fr</a>
      <a href="https://www.linkedin.com/in/adrien-george-8ab775184/" target="_blank" rel="noopener" class="footer-link">
        LinkedIn
        <svg viewBox="0 0 16 16" width="12" height="12" aria-hidden="true">
          <path d="M4 12 12 4M5.5 4H12v6.5" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
      </a>
      <a href="https://github.com/AdrienGeoorge" target="_blank" rel="noopener" class="footer-link">
        GitHub
        <svg viewBox="0 0 16 16" width="12" height="12" aria-hidden="true">
          <path d="M4 12 12 4M5.5 4H12v6.5" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
      </a>
    </div>
    <p class="footer-legal">
      Éditeur : Adrien GEORGE · contact@adriengeorge.fr<br>
      Hébergement : OVH SAS, 2 rue Kellermann, 59100 Roubaix, France (adriengeorge.fr) ·
      GitHub, Inc., 88 Colin P. Kelly Jr. Street, San Francisco, CA 94107, États-Unis (adriengeoorge.github.io)
    </p>
  </footer>
</template>
