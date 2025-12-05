


<template>
  <button
    class="theme-toggle"
    :aria-pressed="isDark.toString()"
    :title="isDark ? 'Switch to light' : 'Switch to dark'"
    @click="toggle"
    @keyup.enter.prevent="toggle"
  >
    <svg
      viewBox="0 0 48 48"
      width="48"
      height="48"
      role="img"
      :aria-label="isDark ? 'Dark mode' : 'Light mode'"
      class="icon"
    >
      <circle class="bg" cx="24" cy="24" r="22" />

      <g class="sun" :class="{ 'sun-hidden': isDark }" transform-origin="24 24">
        <circle class="sun-core" cx="24" cy="24" r="8" />
        <g class="rays">
          <line x1="24" y1="2" x2="24" y2="10" />
          <line x1="24" y1="38" x2="24" y2="46" />
          <line x1="2" y1="24" x2="10" y2="24" />
          <line x1="38" y1="24" x2="46" y2="24" />
          <line x1="7.5" y1="7.5" x2="13" y2="13" />
          <line x1="35" y1="35" x2="40.5" y2="40.5" />
          <line x1="13" y1="35" x2="7.5" y2="40.5" />
          <line x1="35" y1="13" x2="40.5" y2="7.5" />
        </g>
      </g>

      <g class="moon" :class="{ 'moon-visible': isDark }">
        <!-- full circle -->
        <circle class="moon-full" cx="30" cy="18" r="9" />
        <circle class="moon-mask" cx="26" cy="16" r="9" />
      </g>
    </svg>
  </button>
</template>
<script setup>
import { ref } from 'vue'

const isDark = ref(false)

function toggle() {
  isDark.value = !isDark.value
  document.documentElement.style.setProperty('--theme-bg', isDark.value ? '#0f1724' : '#ffffff')
  document.documentElement.style.setProperty('--theme-fg', isDark.value ? '#e6eef8' : '#0f1724')
}
</script>

<style scoped>
.theme-toggle {
  background: transparent;
  border: none;
  padding: 6px;
  border-radius: 8px;
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  transition: transform .12s ease;
}

.theme-toggle:active { transform: scale(.98); }
.theme-toggle:focus{ outline: 2px solid rgba(59,130,246,.35); outline-offset: 3px; }

/* SVG base sizing */
.icon { display:block; }

/* background circle used for mask/contrast */
.bg{
  fill: var(--bg, transparent);
  /* slight stroke to separate from page background */
  stroke: rgba(0,0,0,0.06);
  stroke-width: 1;
  transition: fill .28s ease, stroke .28s ease;
}

.sun-core{
  fill: var(--sun-core, #f6c84c);
  transition: transform .28s cubic-bezier(.2,.9,.2,1), opacity .2s;
}

.rays line{
  stroke: var(--sun-ray, #f6c84c);
  stroke-width: 2;
  stroke-linecap: round;
  transition: stroke-dashoffset .4s ease, opacity .22s;
}

.moon-mask{
  fill: var(--bg, white);
  transform-origin: 24px 24px;
  opacity: 0;
  transform: translateX(-6px) scale(.85);
  transition: opacity .28s ease, transform .35s cubic-bezier(.2,.9,.2,1);
}

.sun-hidden .sun-core{ opacity:0; transform: scale(.6) translateY(2px); }
.sun-hidden .rays line{ opacity:0; transform: translateY(4px); }

.moon-visible .moon-mask{ opacity:1; transform: translateX(0) scale(1); }

@media (prefers-reduced-motion: reduce) {
  .sun-core, .rays line, .moon-full, .moon-mask { transition: none !important; }
}

:root{
  --bg: white;
  --sun-core:#f6c84c;
  --sun-ray:#f6c84c;
  --moon:#cbd5e1;
}
</style>