<template>
  <DiagramFrame title="Oxygen dissociation curve" :caption="caption">
    <template #controls>
      <button v-for="(m, k) in modes" :key="k" class="dg-btn" :class="{ 'is-on': mode === k }" :aria-pressed="mode === k" @click="mode = k">{{ m }}</button>
    </template>
    <svg viewBox="0 0 672 360" role="img" :aria-label="aria">
      <defs>
        <marker id="oc-ax" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 Z" fill="var(--ink)" /></marker>
      </defs>

      <!-- grid -->
      <g class="oc-grid">
        <line v-for="s in [20, 40, 60, 80, 100]" :key="'h' + s" :x1="X(0)" :x2="X(100)" :y1="Y(s)" :y2="Y(s)" />
        <line v-for="p in [20, 40, 60, 80, 100]" :key="'v' + p" :y1="Y(0)" :y2="Y(100)" :x1="X(p)" :x2="X(p)" />
      </g>
      <!-- axes -->
      <line :x1="X(0)" :y1="Y(0)" :x2="X(100) + 22" :y2="Y(0)" stroke="var(--ink)" stroke-width="2" marker-end="url(#oc-ax)" />
      <line :x1="X(0)" :y1="Y(0)" :x2="X(0)" :y2="Y(100) - 18" stroke="var(--ink)" stroke-width="2" marker-end="url(#oc-ax)" />
      <text v-for="p in [0, 20, 40, 60, 80, 100]" :key="'xt' + p" :x="X(p)" :y="Y(0) + 20" text-anchor="middle" font-size="13">{{ p }}</text>
      <text v-for="s in [0, 20, 40, 60, 80, 100]" :key="'yt' + s" :x="X(0) - 8" :y="Y(s) + 5" text-anchor="end" font-size="13">{{ s }}</text>
      <text :x="(X(0) + X(100)) / 2" :y="Y(0) + 44" text-anchor="middle" font-size="15">Partial pressure of oxygen, P<tspan font-size="11" dy="4">O₂</tspan><tspan dy="-4"> (mm Hg)</tspan></text>
      <text x="18" :y="(Y(0) + Y(100)) / 2" text-anchor="middle" font-size="15" :transform="`rotate(-90 18 ${(Y(0) + Y(100)) / 2})`">O₂ saturation of haemoglobin (%)</text>

      <Transition name="dg-fade" mode="out-in">
        <g :key="mode">
          <!-- unloading at rest and during exercise -->
          <g v-if="mode === 'hb'">
            <g v-for="m in marks" :key="m.label">
              <line :x1="X(m.p)" :x2="X(m.p)" :y1="Y(0)" :y2="Y(m.s)" class="oc-dash" />
              <line :x1="X(m.p)" :x2="X(100)" :y1="Y(m.s)" :y2="Y(m.s)" class="oc-dash" />
              <circle :cx="X(m.p)" :cy="Y(m.s)" r="6" class="oc-dot" />
              <text :x="X(m.p) + (m.p > 90 ? -10 : 10)" :y="Y(m.s) + (m.p > 90 ? -12 : 20)" :text-anchor="m.p > 90 ? 'end' : 'start'" font-size="14" font-weight="700">{{ m.label }}: {{ m.s }}%</text>
            </g>
            <!-- brackets for O₂ unloaded -->
            <g v-for="b in brackets" :key="b.t">
              <path :d="`M${b.x - 8} ${Y(98)} H${b.x} V${Y(b.to)} H${b.x - 8}`" fill="none" class="oc-cs" stroke-width="2.5" />
              <text :x="b.x + 8" :y="(Y(98) + Y(b.to)) / 2" font-size="13.5" font-weight="700" class="oc-c">{{ b.t }}</text>
              <text :x="b.x + 8" :y="(Y(98) + Y(b.to)) / 2 + 17" font-size="13" class="oc-c">{{ b.s }}</text>
            </g>
          </g>
          <!-- Bohr: arrow showing the shift to the right -->
          <g v-if="mode === 'bohr'">
            <path :d="`M${X(42)} ${Y(64)} L${X(55)} ${Y(64)}`" stroke="var(--ink)" stroke-width="2.5" fill="none" marker-end="url(#oc-ax)" />
            <text :x="X(57)" :y="Y(64) + 5" font-size="14" font-weight="700">shift to the right</text>
          </g>
        </g>
      </Transition>

      <!-- curves -->
      <path v-if="mode === 'mb'" :d="path(mb)" fill="none" class="oc-mb" stroke-width="4" />
      <path v-if="mode === 'bohr'" :d="path(hbLow)" fill="none" class="oc-bohr" stroke-width="4" stroke-dasharray="9 6" />
      <path :d="path(hb)" fill="none" class="oc-hb" stroke-width="4" />
      <text v-if="mode === 'mb'" :x="X(9)" :y="Y(86)" font-size="15" font-weight="700" class="oc-mbt">myoglobin</text>
      <text :x="X(mode === 'bohr' ? 22 : 54)" :y="mode === 'bohr' ? Y(80) : Y(76)" font-size="15" font-weight="700" class="oc-hbt">{{ mode === 'bohr' ? 'pH 7.4' : 'haemoglobin' }}</text>
      <text v-if="mode === 'bohr'" :x="X(52)" :y="Y(40)" font-size="15" font-weight="700" class="oc-bt">pH 7.2 (more CO₂)</text>

      <!-- the reader line -->
      <line :x1="X(po2)" :x2="X(po2)" :y1="Y(0)" :y2="Y(100)" class="oc-read" />
      <circle :cx="X(po2)" :cy="Y(100 * hb(po2))" r="5" class="oc-hbdot" />
      <circle v-if="mode === 'mb'" :cx="X(po2)" :cy="Y(100 * mb(po2))" r="5" class="oc-mbdot" />
      <circle v-if="mode === 'bohr'" :cx="X(po2)" :cy="Y(100 * hbLow(po2))" r="5" class="oc-bdot" />
    </svg>

    <label class="oc-slider">
      <span>Slide P<sub>O₂</sub>: <b>{{ po2 }} mm Hg</b></span>
      <input v-model.number="po2" type="range" min="0" max="100" step="1" aria-label="Partial pressure of oxygen" />
      <span class="oc-read-out">
        Hb <b>{{ pct(hb) }}%</b>
        <template v-if="mode === 'mb'"> · myoglobin <b>{{ pct(mb) }}%</b></template>
        <template v-if="mode === 'bohr'"> · Hb at pH 7.2 <b>{{ pct(hbLow) }}%</b></template>
      </span>
    </label>
  </DiagramFrame>
</template>

<script setup>
import { ref, computed } from 'vue'
import DiagramFrame from './DiagramFrame.vue'

const X = (p) => 70 + p * 5.2
const Y = (s) => 300 - s * 2.5

// Sigmoid fitted to the slide's numbers: 98% at 100 mm Hg (lungs), 70% at 40 mm Hg (tissues at rest).
const N = 3.32
const hill = (p50) => (p) => (p <= 0 ? 0 : 1 / (1 + (p50 / p) ** N))
const hb = hill(31)
const hbLow = hill(40) // lower pH / higher CO₂: curve moves right
const mb = (p) => p / (p + 2.8) // hyperbolic, high affinity

// PO₂ where haemoglobin is 18% saturated (tissues during exercise, from the slide)
const pEx = 31 / (1 / 0.18 - 1) ** (1 / N)

const marks = [
  { p: 100, s: 98, label: 'Lungs' },
  { p: 40, s: 70, label: 'Tissues at rest' },
  { p: Math.round(pEx), s: 18, label: 'Tissues during exercise' }
]
const brackets = [
  { x: X(100) + 14, to: 70, t: '28%', s: 'at rest' },
  { x: X(86), to: 18, t: '80% during', s: 'exercise' }
]

const modes = { hb: 'Haemoglobin', mb: 'vs myoglobin', bohr: 'Bohr effect' }
const mode = ref('hb')
const po2 = ref(40)
const pct = (f) => Math.round(100 * f(po2.value))

function path(f) {
  let d = ''
  for (let p = 0; p <= 100; p += 1) d += `${p ? ' L' : 'M'}${X(p).toFixed(1)} ${Y(100 * f(p)).toFixed(1)}`
  return d
}

const aria = computed(() => ({
  hb: 'Sigmoid oxygen dissociation curve of haemoglobin: 98% saturated at the lungs, 70% at tissues at rest, 18% at tissues during exercise',
  mb: 'Myoglobin curve is hyperbolic and to the left of the sigmoid haemoglobin curve',
  bohr: 'At lower pH (more carbon dioxide) the haemoglobin curve shifts to the right'
}[mode.value]))

const caption = computed(() => ({
  hb: 'The curve is <b>sigmoid (S-shaped)</b> because of <b>cooperative binding</b>. At the <b>lungs</b> (high P<sub>O₂</sub>) Hb is up to <b>98%</b> saturated. At the <b>tissues</b> (low P<sub>O₂</sub>) <b>oxyhaemoglobin dissociates to release oxygen</b>: 98% − 70% = <b>28%</b> unloaded at rest, 98% − 18% = <b>80%</b> during exercise. The <b>steep part</b> shows a small drop in P<sub>O₂</sub> unloading a lot of O₂.',
  mb: '<b>Myoglobin</b> (stores O₂ in muscle) has a <b>hyperbolic</b> curve to the <b>left</b> of haemoglobin: it has a <b>higher affinity</b> for O₂ and binds only 1 O₂, with no cooperative binding. It releases its O₂ only when P<sub>O₂</sub> is <b>very low</b>.',
  bohr: 'In very active tissues, more <b>CO₂</b> forms carbonic acid, which releases <b>H⁺</b> and <b>lowers the pH</b>. This <b>decreases the affinity</b> of haemoglobin for O₂, so the curve <b>shifts to the right</b> and <b>oxyhaemoglobin dissociates to release more oxygen</b>: the <b>Bohr effect / Bohr shift</b>. Slide to the same P<sub>O₂</sub> to compare.'
}[mode.value]))
</script>

<style scoped>
.oc-grid line { stroke: var(--rule); stroke-width: 1; }
.oc-dash { stroke: var(--ink); stroke-width: 1.5; stroke-dasharray: 5 4; opacity: 0.7; }
.oc-dot { fill: var(--box); stroke: var(--ink); stroke-width: 2.5; }
.oc-hb { stroke: #d6332b; }
.oc-bohr { stroke: #d6332b; }
.oc-mb { stroke: var(--ink); }
.dg__body text.oc-hbt, .dg__body text.oc-bt { fill: #d6332b; }
.dg__body text.oc-mbt { fill: var(--ink); }
.dg__body text.oc-c { fill: var(--c, var(--vp-c-brand-1)); }
.oc-cs { stroke: var(--c, var(--vp-c-brand-1)); }
.oc-read { stroke: var(--c, var(--vp-c-brand-1)); stroke-width: 2; stroke-dasharray: 3 3; }
.oc-hbdot, .oc-bdot { fill: #d6332b; stroke: var(--box); stroke-width: 2; }
.oc-mbdot { fill: var(--ink); stroke: var(--box); stroke-width: 2; }
.dark .oc-hb, .dark .oc-bohr { stroke: #ff7a70; }
.dark .dg__body text.oc-hbt, .dark .dg__body text.oc-bt { fill: #ff7a70; }
.dark .oc-hbdot, .dark .oc-bdot { fill: #ff7a70; }
.oc-slider { display: flex; flex-wrap: wrap; align-items: center; gap: 6px 14px; margin-top: 6px; font-size: 0.95rem; }
.oc-slider input { flex: 1 1 180px; accent-color: var(--c, var(--vp-c-brand-1)); }
.oc-read-out { white-space: nowrap; }
</style>
