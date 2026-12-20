<template>
  <div class="map-card">
    <svg viewBox="0 0 600 210" preserveAspectRatio="xMaxYMid slice" role="img" aria-label="Carte de Paris et de la petite couronne">
      <rect width="600" height="210" fill="#e4eadf"/>

      <g fill="none" stroke="#ffffff" stroke-width="3" stroke-linecap="round">
        <path d="M70 0 C60 70 80 140 60 210"/>
        <path d="M170 0 C180 80 160 150 175 210"/>
        <path d="M0 60 C120 50 200 75 300 55"/>
        <path d="M0 150 C90 160 160 140 250 150"/>
        <path d="M430 0 C440 40 470 70 520 80 C560 88 590 100 600 110"/>
        <path d="M520 0 C510 50 530 90 600 60"/>
        <path d="M600 170 C540 160 500 190 470 210"/>
        <path d="M390 210 C400 180 380 160 350 150"/>
        <path d="M230 0 C250 30 270 40 300 45"/>
        <path d="M388 110 L300 20 M388 110 L470 10 M388 110 L560 120 M388 110 L500 210 M388 110 L300 200 M388 110 L230 110"/>
      </g>

      <ellipse cx="388" cy="110" rx="108" ry="62" fill="#f2efe4" stroke="#ffffff" stroke-width="6"/>
      <g fill="none" stroke="#ffffff" stroke-width="2.5">
        <path d="M388 48 V172 M280 110 H496 M312 66 L464 154 M312 154 L464 66"/>
      </g>

      <ellipse cx="268" cy="110" rx="13" ry="28" fill="#bdd5a6"/>
      <ellipse cx="530" cy="122" rx="26" ry="15" fill="#bdd5a6"/>

      <path d="M600 110 C560 125 520 150 470 135 C430 122 420 100 388 108 C350 118 320 140 290 120 C260 100 250 60 280 40 C300 26 320 30 330 10"
            fill="none" stroke="#a9c8e6" stroke-width="12" stroke-linecap="round"/>

      <g font-family="silka medium, sans-serif" font-size="15" fill="#2b2b2b">
        <text x="183" y="110">92</text>
        <text x="490" y="52">93</text>
        <text x="548" y="168">94</text>
      </g>

      <circle class="map-pulse" cx="388" cy="110" r="28" fill="#3b82f6" opacity="0.15"/>
      <circle cx="388" cy="110" r="10" fill="#3b82f6" stroke="#ffffff" stroke-width="3"/>
    </svg>
    <div class="map-label">Paris et petite couronne</div>
  </div>
</template>
