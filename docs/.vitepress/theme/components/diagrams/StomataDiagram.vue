<template>
  <DiagramFrame title="Stomatal opening and closing (K⁺ ions)" :caption="cur.note">
    <template #controls>
      <button v-for="(m, k) in modes" :key="k" class="dg-btn" :class="{ 'is-on': mode === k }" :aria-pressed="mode === k" @click="setMode(k)">{{ m.label }}</button>
      <span class="st-sep"></span>
      <button class="dg-btn" :disabled="step === 0" @click="step--">← Back</button>
      <button class="dg-btn is-on" @click="step = step === last ? 0 : step + 1">{{ step === 0 ? 'Start' : step === last ? 'Start again' : 'Next →' }}</button>
      <span class="st-count">step {{ step }} / {{ last }}</span>
    </template>
    <div class="st-scroll">
      <svg viewBox="0 0 640 340" role="img" :aria-label="`Guard cells, stoma ${g > 0.5 ? 'open' : 'closed'}`">
        <defs>
          <marker id="st-a" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0 0 L10 5 L0 10 Z" fill="#1d2b44" /></marker>
          <marker id="st-w" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0 0 L10 5 L0 10 Z" fill="#1f6fd1" /></marker>
        </defs>
        <!-- subsidiary / epidermal cells -->
        <rect x="0" y="0" width="640" height="340" class="st-bg" />
        <path d="M0 110 C120 90 150 30 160 0 M0 240 C120 250 150 310 170 340 M640 110 C520 90 490 30 480 0 M640 240 C520 250 490 310 470 340" class="st-wall" />
        <text x="22" y="176" font-size="14" font-weight="700" class="st-in">subsidiary cell</text>
        <text x="618" y="176" text-anchor="end" font-size="14" font-weight="700" class="st-in">subsidiary cell</text>

        <!-- pore -->
        <path :d="pore" class="st-pore" />
        <!-- guard cells -->
        <g v-for="s in [-1, 1]" :key="s">
          <path :d="cell(s)" class="st-cell" />
          <path :d="inner(s)" class="st-thick" />
          <ellipse v-for="(c, i) in chloros(s)" :key="i" :cx="c[0]" :cy="c[1]" rx="9" ry="6" class="st-chl" />
          <circle v-for="(c, i) in kDots(s)" :key="'k' + i" :cx="c[0]" :cy="c[1]" r="8.5" class="st-k" />
          <text v-for="(c, i) in kDots(s)" :key="'kt' + i" :x="c[0]" :y="c[1] + 4" text-anchor="middle" font-size="9.5" font-weight="700" class="st-kt">K⁺</text>
        </g>
        <text x="320" y="326" text-anchor="middle" font-size="14" font-weight="700" class="st-in">{{ g > 0.5 ? 'stoma open' : 'stoma closed' }}</text>
        <text x="630" y="24" text-anchor="end" font-size="13" class="st-in">thick inner walls · thin outer walls</text>

        <!-- blue light + proton pump -->
        <Transition name="dg-fade">
          <g v-if="has('light')">
            <path d="M200 8 L186 30 L198 30 L184 54" fill="none" stroke="#2f62d9" stroke-width="4" stroke-linejoin="round" />
            <text x="208" y="26" font-size="14" font-weight="700" class="st-blue">blue light</text>
          </g>
        </Transition>
        <g v-for="s in [-1, 1]" :key="'p' + s">
          <Transition name="dg-fade">
            <g v-if="has('pump') || has('pumpOff')">
              <circle :cx="320 + s * (outerX(0.5) + 2)" cy="170" r="13" :class="has('pumpOff') ? 'st-pump-off' : 'st-pump'" />
              <text :x="320 + s * (outerX(0.5) + 2)" y="175" text-anchor="middle" font-size="11" font-weight="700" class="st-in">H⁺</text>
            </g>
          </Transition>
          <Transition name="dg-fade">
            <g v-if="has('hOut')">
              <line :x1="320 + s * (outerX(0.38) + 4)" y1="130" :x2="320 + s * (outerX(0.38) + 56)" y2="112" stroke="#1d2b44" stroke-width="3" marker-end="url(#st-a)" />
              <text :x="320 + s * (outerX(0.38) + 66)" y="110" :text-anchor="s < 0 ? 'end' : 'start'" font-size="15" font-weight="700" class="st-in">H⁺ out</text>
            </g>
          </Transition>
          <Transition name="dg-fade">
            <g v-if="has('kIn') || has('kOut')">
              <line v-bind="arrow(s, 0.62, 58, has('kIn'))" stroke="#7a3fc2" stroke-width="3" marker-end="url(#st-a)" />
              <text :x="320 + s * (outerX(0.62) + 68)" y="218" :text-anchor="s < 0 ? 'end' : 'start'" font-size="15" font-weight="700" class="st-in">{{ has('kIn') ? 'K⁺ in' : 'K⁺ out' }}</text>
            </g>
          </Transition>
          <Transition name="dg-fade">
            <g v-if="has('wIn') || has('wOut')">
              <line v-bind="arrow(s, 0.82, 64, has('wIn'), 30)" stroke="#1f6fd1" stroke-width="3.5" marker-end="url(#st-w)" />
              <text :x="320 + s * (outerX(0.82) + 72)" y="272" :text-anchor="s < 0 ? 'end' : 'start'" font-size="15" font-weight="700" class="st-water">H₂O {{ has('wIn') ? 'in' : 'out' }}</text>
            </g>
          </Transition>
        </g>
      </svg>
    </div>
  </DiagramFrame>
</template>

<script setup>
import { ref, computed, watch, onBeforeUnmount } from 'vue'
import DiagramFrame from './DiagramFrame.vue'

const modes = {
  open: {
    label: 'Opening (day)',
    start: { g: 0, k: 0 },
    steps: [
      { g: 0, k: 0, show: [], note: 'The stoma is <b>closed</b>: the guard cells are <b>flaccid</b>. Guard cells have a <b>thicker inner wall</b>, a <b>thinner outer wall</b> and <b>chloroplasts</b>. Press <b>Start</b>.' },
      { g: 0, k: 0, show: ['light', 'pump'], note: 'During the <b>daytime</b>, <b>blue light activates the proton pump</b> in the guard cell membrane.' },
      { g: 0, k: 0, show: ['light', 'pump', 'hOut'], note: '<b>H⁺ is pumped out</b> of the guard cell. This creates an <b>electrochemical gradient</b> across the plasma membrane of the guard cell.' },
      { g: 0, k: 1, show: ['light', 'pump', 'kIn'], note: '<b>K⁺ diffuses into the guard cell</b> through specific membrane channels, so the <b>K⁺ concentration in the guard cells increases</b>.' },
      { g: 0, k: 1, show: ['light', 'pump', 'wIn'], note: 'The guard cells become <b>hypertonic</b>, so their <b>water potential is reduced</b>. Water from the subsidiary cells <b>diffuses into the guard cells by osmosis</b>.' },
      { g: 1, k: 1, show: ['light', 'pump'], note: 'The guard cells become <b>more turgid</b>. The <b>thin outer walls expand</b> easily, so the guard cells <b>bow outward</b> and the <b>stoma opens</b>.' }
    ]
  },
  close: {
    label: 'Closing (night)',
    start: { g: 1, k: 1 },
    steps: [
      { g: 1, k: 1, show: [], note: 'The stoma is <b>open</b>: the guard cells are <b>turgid</b> and full of K⁺. Press <b>Start</b>.' },
      { g: 1, k: 1, show: ['pumpOff'], note: 'During the <b>night time</b>, the <b>proton pump is inactivated</b>.' },
      { g: 1, k: 0, show: ['pumpOff', 'kOut'], note: '<b>K⁺ diffuses out</b> of the guard cells into the subsidiary cells.' },
      { g: 1, k: 0, show: ['pumpOff', 'wOut'], note: 'The guard cells become <b>hypotonic</b> and their <b>water potential increases</b>. Water <b>diffuses out of the guard cells by osmosis</b> into the subsidiary cells.' },
      { g: 0, k: 0, show: ['pumpOff'], note: 'The guard cells become <b>less turgid (flaccid)</b>, which <b>closes the stoma</b>.' }
    ]
  }
}

const mode = ref('open')
const step = ref(0)
const last = computed(() => modes[mode.value].steps.length - 1)
const cur = computed(() => modes[mode.value].steps[step.value])
const has = (k) => cur.value.show.includes(k)
function setMode(k) { mode.value = k; step.value = 0 }

// Animated shape values: g = how open the pore is, k = how much K⁺ is inside.
const g = ref(0)
const k = ref(0)
let raf = 0
function tween() {
  cancelAnimationFrame(raf)
  const to = cur.value
  const reduce = typeof window !== 'undefined' && window.matchMedia('(prefers-reduced-motion: reduce)').matches
  if (reduce) { g.value = to.g; k.value = to.k; return }
  const g0 = g.value, k0 = k.value, t0 = performance.now(), dur = 650
  const tick = (t) => {
    const p = Math.min(1, (t - t0) / dur)
    const e = p < 0.5 ? 2 * p * p : 1 - (-2 * p + 2) ** 2 / 2
    g.value = g0 + (to.g - g0) * e
    k.value = k0 + (to.k - k0) * e
    if (p < 1) raf = requestAnimationFrame(tick)
  }
  raf = requestAnimationFrame(tick)
}
watch([mode, step], ([m], [om]) => {
  if (m !== om) { g.value = modes[m].start.g; k.value = modes[m].start.k }
  tween()
})
onBeforeUnmount(() => cancelAnimationFrame(raf))

// Guard cell geometry (left cell; s = -1 left, +1 right mirrors it).
const TOP = 50, BOT = 290
const innerC = () => 70 * g.value // control-point offset of the inner wall from the midline
const outerC = () => 100 + 80 * g.value // cubic, so the cells look bean-shaped
const bez = (c, t) => 2 * t * (1 - t) * c // horizontal offset of a quadratic curve at t
const outerX = (t) => 3 * t * (1 - t) * outerC()
const innerX = (t) => bez(innerC(), t)
const yAt = (t) => TOP + (BOT - TOP) * t

const cell = (s) => `M320 ${TOP} Q${320 + s * innerC()} 170 320 ${BOT} C${320 + s * outerC()} ${BOT} ${320 + s * outerC()} ${TOP} 320 ${TOP} Z`
const inner = (s) => `M320 ${TOP} Q${320 + s * innerC()} 170 320 ${BOT}`
const pore = computed(() => `M320 ${TOP} Q${320 - innerC()} 170 320 ${BOT} Q${320 + innerC()} 170 320 ${TOP} Z`)

const chloros = (s) => [0.22, 0.5, 0.78].map((t) => [320 + s * (innerX(t) + (outerX(t) - innerX(t)) * 0.7), yAt(t)])
const kSpots = [[0.3, 0.35], [0.4, 0.55], [0.6, 0.4], [0.7, 0.6], [0.5, 0.3], [0.36, 0.25], [0.64, 0.28]]
const kDots = (s) => {
  const n = Math.round(1 + k.value * (kSpots.length - 1))
  return kSpots.slice(0, n).map(([t, f]) => [320 + s * (innerX(t) + (outerX(t) - innerX(t)) * f), yAt(t)])
}
// An arrow across the outer wall at height t; inward or outward.
function arrow(s, t, len, inward, dy = 0) {
  const wall = outerX(t)
  const a = [320 + s * (wall + len), yAt(t) + dy]
  const b = [320 + s * (wall - 6), yAt(t)]
  const [p, q] = inward ? [a, b] : [b, a]
  return { x1: p[0], y1: p[1], x2: q[0], y2: q[1] }
}
</script>

<style scoped>
.st-scroll { overflow-x: auto; }
.st-scroll svg { display: block; width: 100%; min-width: 480px; }
.st-sep { width: 1px; align-self: stretch; margin: 0 4px; background: var(--rule); }
.st-count { align-self: center; font-size: 0.9rem; opacity: 0.75; }
.st-bg { fill: #e8f2dc; }
.st-wall { fill: none; stroke: #9bb58a; stroke-width: 3; }
.st-pore { fill: #314032; }
.st-cell { fill: #bfe3c9; stroke: #1d2b44; stroke-width: 2.5; }
.st-thick { fill: none; stroke: #1d2b44; stroke-width: 8; stroke-linecap: round; }
.st-chl { fill: #3f9a4a; stroke: #1d2b44; stroke-width: 1.2; }
.st-k { fill: #c9a6f2; stroke: #5b2a9c; stroke-width: 1.5; }
.dg__body text.st-kt { fill: #3a1670; }
.dg__body text.st-in { fill: #1d2b44; }
.dg__body text.st-blue { fill: #2f62d9; }
.dg__body text.st-water { fill: #1f6fd1; }
.st-pump { fill: #ffd84d; stroke: #1d2b44; stroke-width: 2; }
.st-pump-off { fill: #d9d9d9; stroke: #1d2b44; stroke-width: 2; stroke-dasharray: 3 3; }
</style>
