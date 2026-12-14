<template>
  <DiagramFrame title="Carbon dioxide transport" :caption="note">
    <template #controls>
      <button v-for="(m, k) in modes" :key="k" class="dg-btn" :class="{ 'is-on': mode === k }" :aria-pressed="mode === k" @click="setMode(k)">{{ m.label }}</button>
      <span class="co-sep"></span>
      <button class="dg-btn" :disabled="step === 0" @click="step--">← Back</button>
      <button class="dg-btn is-on" @click="step = step === last ? 0 : step + 1">{{ step === 0 ? 'Start' : step === last ? 'Start again' : 'Next →' }}</button>
      <span class="co-count">step {{ step }} / {{ last }}</span>
    </template>
    <div class="co-scroll">
      <svg viewBox="0 0 780 410" role="img" :aria-label="modes[mode].aria">
        <defs>
          <marker id="co-a" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0 0 L10 5 L0 10 Z" fill="var(--ink)" /></marker>
          <marker id="co-c" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0 0 L10 5 L0 10 Z" class="co-cfill" /></marker>
        </defs>

        <!-- places -->
        <rect x="0" y="0" width="110" height="410" :class="mode === 'tis' ? 'co-tissue' : 'co-alv'" />
        <rect x="110" y="0" width="60" height="410" class="co-inter" />
        <rect x="170" y="0" width="610" height="410" class="co-plasma" />
        <ellipse cx="500" cy="265" rx="250" ry="115" class="co-rbc" />
        <text x="55" y="28" text-anchor="middle" font-size="14" font-weight="700" class="co-in">{{ mode === 'tis' ? 'Tissue cell' : 'Alveolus' }}</text>
        <text x="140" y="22" text-anchor="middle" font-size="11.5" class="co-in">interstitial</text>
        <text x="140" y="36" text-anchor="middle" font-size="11.5" class="co-in">fluid</text>
        <text x="250" y="28" font-size="14" font-weight="700" class="co-in">Blood plasma</text>
        <text x="500" y="374" text-anchor="middle" font-size="14" font-weight="700" class="co-in">Red blood cell</text>

        <g v-for="it in items" :key="it.id" :class="cls(it)">
          <line v-for="(a, i) in it.arrows || []" :key="i" :x1="dir(a)[0]" :y1="dir(a)[1]" :x2="dir(a)[2]" :y2="dir(a)[3]" class="co-line" stroke-width="3" :marker-end="isNow(it) ? 'url(#co-c)' : 'url(#co-a)'" />
          <text v-for="(t, i) in it.texts" :key="'t' + i" :x="t[0]" :y="t[1]" :text-anchor="t[3] || 'start'" :font-size="t[4] || 16" :font-weight="t[5] === false ? 400 : 700" :font-style="t[6] ? 'italic' : null" class="co-in">{{ typeof t[2] === 'function' ? t[2](mode) : t[2] }}</text>
        </g>
      </svg>
    </div>
  </DiagramFrame>
</template>

<script setup>
import { ref, computed } from 'vue'
import DiagramFrame from './DiagramFrame.vue'

const modes = {
  tis: {
    label: 'At respiring tissue',
    aria: 'At respiring tissue, carbon dioxide is carried dissolved in plasma, as carbaminohaemoglobin, and mostly as bicarbonate ions',
    notes: [
      'At <b>respiring tissue</b> CO₂ is picked up by the blood in <b>3 ways</b>. Press <b>Start</b>.',
      'CO₂ diffuses from the tissue cells into the <b>interstitial fluid</b>, then into the blood. Some CO₂ stays <b>dissolved in the blood plasma</b> (about <b>10%</b>).',
      'In the red blood cell, CO₂ <b>binds to the amino group of haemoglobin</b>, forming <b>carbaminohaemoglobin</b> (HbCO₂, about <b>30%</b>).',
      'CO₂ reacts with H₂O, forming <b>carbonic acid (H₂CO₃)</b>, catalysed by <b>carbonic anhydrase</b>. H₂CO₃ dissociates into a <b>bicarbonate ion (HCO₃⁻)</b> and a <b>hydrogen ion (H⁺)</b>.',
      '<b>H⁺ binds with haemoglobin</b>, forming <b>haemoglobinic acid (HHb)</b>. Haemoglobin acts as a <b>buffer</b>, preventing the decrease of blood pH (preventing the Bohr shift).',
      '<b>HCO₃⁻ diffuses into the blood plasma</b> and is carried to the lungs (about <b>70%</b> of CO₂). <b>Cl⁻ diffuses into</b> the red blood cell to keep the charge balanced: the <b>chloride shift</b>.'
    ]
  },
  lung: {
    label: 'At the lungs',
    aria: 'At the lungs the process reverses: bicarbonate re-enters the red blood cell and carbon dioxide is released to the alveolus',
    notes: [
      'At the <b>lungs</b>, a <b>reverse process</b> occurs. Press <b>Start</b>.',
      '<b>HCO₃⁻ diffuses back</b> from the plasma into the red blood cell, causing <b>Cl⁻ to move out</b> of the red blood cell.',
      'HCO₃⁻ combines with <b>H⁺ (released from haemoglobin)</b>, forming H₂CO₃, which <b>dissociates into CO₂ and H₂O</b>, catalysed by <b>carbonic anhydrase</b>.',
      'CO₂ is also <b>unloaded from haemoglobin</b> and diffuses into the blood plasma.',
      'CO₂ in the plasma diffuses into the <b>interstitial fluid</b>, then into the <b>alveolar space</b>, and is <b>expelled during exhalation</b>.'
    ]
  }
}

// Geometry is drawn for the tissue (flow to the right); at the lungs every arrow is reversed.
const items = [
  { id: 'plasma', tis: 1, lung: 4, arrows: [[30, 80, 330, 80]],
    texts: [[340, 76, 'CO₂ dissolved in plasma'], [340, 96, 'about 10%', 'start', 14, false]] },
  { id: 'carb', tis: 2, lung: 3, arrows: [[30, 268, 250, 268]],
    texts: [[262, 273, (m) => (m === 'tis' ? 'CO₂ + Hb  →  HbCO₂' : 'CO₂ + Hb  ←  HbCO₂')], [262, 293, 'carbaminohaemoglobin · about 30%', 'start', 13.5, false]] },
  { id: 'acid', tis: 3, lung: 2, arrows: [[30, 200, 290, 200], [384, 200, 424, 200], [488, 200, 528, 200]],
    texts: [[300, 206, 'CO₂ + H₂O'], [430, 206, 'H₂CO₃'], [534, 206, 'HCO₃⁻ + H⁺'], [404, 228, 'carbonic anhydrase', 'middle', 13, false, true]] },
  { id: 'hhb', tis: 4, lung: 2, arrows: [[612, 212, 612, 306]],
    texts: [[560, 330, (m) => (m === 'tis' ? 'H⁺ + Hb  →  HHb' : 'H⁺ + Hb  ←  HHb'), 'middle'], [560, 350, 'haemoglobinic acid · Hb acts as a buffer', 'middle', 13, false]] },
  { id: 'hco3', tis: 5, lung: 1, arrows: [[560, 186, 690, 104], [760, 186, 726, 222]],
    texts: [[772, 62, 'HCO₃⁻ in plasma', 'end'], [772, 82, 'about 70%', 'end', 14, false], [772, 158, (m) => (m === 'tis' ? 'Cl⁻ in' : 'Cl⁻ out'), 'end', 15], [772, 176, 'chloride shift', 'end', 13, false]] }
]

const mode = ref('tis')
const step = ref(0)
const last = computed(() => modes[mode.value].notes.length - 1)
const note = computed(() => modes[mode.value].notes[step.value])
function setMode(k) { mode.value = k; step.value = 0 }

const dir = (a) => (mode.value === 'tis' ? a : [a[2], a[3], a[0], a[1]])
const isNow = (it) => it[mode.value] === step.value
function cls(it) {
  const s = it[mode.value]
  if (step.value === 0) return 'co-hide'
  if (s > step.value) return 'co-hide'
  return s === step.value ? 'co-now' : 'co-done'
}
</script>

<style scoped>
.co-scroll { overflow-x: auto; }
.co-scroll svg { display: block; width: 100%; min-width: 560px; }
.co-sep { width: 1px; align-self: stretch; margin: 0 4px; background: var(--rule); }
.co-count { align-self: center; font-size: 0.9rem; opacity: 0.75; }
.co-tissue { fill: #f1dcc0; }
.co-alv { fill: #d6e9f5; }
.co-inter { fill: #e3f1f0; }
.co-plasma { fill: #fbe3df; }
.co-rbc { fill: #f2a5a0; stroke: #1d2b44; stroke-width: 2.5; }
.dg__body text.co-in { fill: #1d2b44; }
.co-line { stroke: #1d2b44; }
.co-cfill { fill: var(--c, var(--vp-c-brand-1)); }
g { transition: opacity 0.35s ease; }
.co-hide { opacity: 0; }
.co-done { opacity: 0.55; }
.co-now .co-line { stroke: var(--c, var(--vp-c-brand-1)); stroke-width: 4; }
@media (prefers-reduced-motion: reduce) { g { transition: none; } }
</style>
