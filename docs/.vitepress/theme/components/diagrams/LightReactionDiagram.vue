<template>
  <DiagramFrame title="Light-dependent reaction (thylakoid membrane)" :caption="cur.note">
    <template #controls>
      <button v-for="(m, k) in modes" :key="k" class="dg-btn" :class="{ 'is-on': mode === k }" :aria-pressed="mode === k" @click="setMode(k)">{{ m.label }}</button>
      <span class="lr-sep"></span>
      <button class="dg-btn" :disabled="step === 0" @click="step--">← Back</button>
      <button class="dg-btn is-on" @click="step = step === last ? 0 : step + 1">{{ step === 0 ? 'Start' : step === last ? 'Start again' : 'Next →' }}</button>
      <span class="lr-count">step {{ step }} / {{ last }}</span>
    </template>
    <div class="lr-scroll">
      <svg viewBox="0 0 820 390" role="img" :aria-label="modes[mode].label + ', step ' + step">
        <defs>
          <marker id="lr-a" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0 L10 5 L0 10 Z" fill="var(--ink)" /></marker>
          <marker id="lr-e" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0 L10 5 L0 10 Z" fill="#c2410c" /></marker>
          <marker id="lr-l" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0 L10 5 L0 10 Z" fill="#d49b00" /></marker>
        </defs>

        <text x="10" y="24" font-size="16" font-weight="700">stroma</text>
        <text x="10" y="382" font-size="16" font-weight="700">thylakoid space (lumen)</text>

        <!-- thylakoid membrane -->
        <rect x="0" y="150" width="820" height="60" fill="#d7ecc9" />
        <line x1="0" x2="820" y1="150" y2="150" stroke="var(--ink)" stroke-width="2" />
        <line x1="0" x2="820" y1="210" y2="210" stroke="var(--ink)" stroke-width="2" />
        <text x="726" y="204" text-anchor="end" font-size="13" class="lr-in">thylakoid membrane</text>

        <!-- H⁺ build-up in the thylakoid space -->
        <g v-show="has('hlumen')" class="lr-fade">
          <text v-for="(p, i) in hPos" :key="i" :x="p[0]" :y="p[1]" font-size="14" font-weight="700">H⁺</text>
        </g>

        <!-- components -->
        <g v-for="c in parts" :key="c.id" class="lr-cx" :class="{ 'is-dim': dim(c.id), 'is-hl': hl(c.id) }">
          <rect v-if="c.w" :x="c.x" :y="c.y" :width="c.w" :height="c.h" rx="12" :fill="c.fill" stroke="var(--ink)" stroke-width="2.5" />
          <circle v-else :cx="c.x" :cy="c.y" :r="c.r" :fill="c.fill" stroke="var(--ink)" stroke-width="2.5" />
          <text v-for="(t, i) in c.t" :key="i" :x="t[0]" :y="t[1]" text-anchor="middle" :font-size="t[3] || 14" font-weight="700" class="lr-in">{{ t[2] }}</text>
        </g>
        <!-- ATP synthase head -->
        <g class="lr-cx" :class="{ 'is-hl': hl('atp') }">
          <rect x="748" y="140" width="24" height="80" fill="#f4a3a3" stroke="var(--ink)" stroke-width="2.5" />
          <circle cx="760" cy="108" r="30" fill="#f4a3a3" stroke="var(--ink)" stroke-width="2.5" />
          <text x="760" y="104" text-anchor="middle" font-size="12" font-weight="700" class="lr-in">ATP</text>
          <text x="760" y="118" text-anchor="middle" font-size="12" font-weight="700" class="lr-in">synthase</text>
        </g>

        <!-- light -->
        <path v-show="has('L2')" d="M70 40 l8 10 l-12 8 l12 8 l-12 8 l12 8 l-6 10 L104 128" fill="none" stroke="#d49b00" stroke-width="3" marker-end="url(#lr-l)" class="lr-fade" />
        <text v-show="has('L2')" x="40" y="36" font-size="14" font-weight="700" class="lr-light">light</text>
        <path v-show="has('L1')" d="M440 40 l8 10 l-12 8 l12 8 l-12 8 l12 8 l-6 10 L474 128" fill="none" stroke="#d49b00" stroke-width="3" marker-end="url(#lr-l)" class="lr-fade" />
        <text v-show="has('L1')" x="410" y="36" font-size="14" font-weight="700" class="lr-light">light</text>

        <!-- electron flow -->
        <path v-for="s in ePaths" v-show="has(s.k)" :key="s.k + s.d" :d="s.d" fill="none" stroke="#c2410c" stroke-width="3" stroke-dasharray="6 4" marker-end="url(#lr-e)" class="lr-fade" />

        <!-- photolysis -->
        <g v-show="has('water')" class="lr-fade">
          <line x1="110" y1="300" x2="110" y2="212" stroke="#c2410c" stroke-width="3" stroke-dasharray="6 4" marker-end="url(#lr-e)" />
          <text x="20" y="324" font-size="15" font-weight="700">H₂O → 2H⁺ + 2e⁻ + ½O₂</text>
          <text x="20" y="344" font-size="13">photolysis of water</text>
        </g>

        <!-- H⁺ pumped by the cytochrome complex -->
        <g v-show="has('pump')" class="lr-fade">
          <line x1="352" y1="70" x2="352" y2="290" stroke="var(--ink)" stroke-width="2" marker-end="url(#lr-a)" />
          <text x="358" y="80" font-size="13" font-weight="700">H⁺</text>
        </g>

        <!-- chemiosmosis -->
        <g v-show="has('atp')" class="lr-fade">
          <line x1="790" y1="300" x2="790" y2="150" class="lr-hflow" stroke-width="4" marker-end="url(#lr-a)" />
          <text x="796" y="318" text-anchor="end" font-size="13" font-weight="700">H⁺</text>
          <text x="760" y="60" text-anchor="middle" font-size="15" font-weight="700" class="lr-out">ADP + Pi → ATP</text>
        </g>

        <!-- NADPH -->
        <g v-show="has('nadph')" class="lr-fade">
          <text x="640" y="38" text-anchor="middle" font-size="15" font-weight="700" class="lr-out">NADP⁺ + H⁺ → NADPH</text>
          <line x1="650" y1="104" x2="650" y2="50" stroke="var(--ink)" stroke-width="2" marker-end="url(#lr-a)" />
        </g>
      </svg>
    </div>
    <p v-if="step === last" class="lr-products">
      <b>Products:</b>
      <span v-for="p in modes[mode].products" :key="p" class="lr-tok">{{ p }}</span>
    </p>
  </DiagramFrame>
</template>

<script setup>
import { ref, computed } from 'vue'
import DiagramFrame from './DiagramFrame.vue'

const parts = [
  { id: 'ps2', x: 60, y: 120, w: 100, h: 120, fill: '#b9e3c6', t: [[110, 232, 'PS II', 15]] },
  { id: 'ps2', x: 110, y: 182, r: 24, fill: '#f8d866', t: [[110, 187, 'P680', 13]] },
  { id: 'ps2', x: 152, y: 120, r: 13, fill: '#fff6cf', t: [[152, 101, 'primary acceptor', 11]] },
  { id: 'pq', x: 215, y: 182, r: 19, fill: '#f8d866', t: [[215, 187, 'Pq', 14]] },
  { id: 'cyt', x: 262, y: 120, w: 80, h: 120, fill: '#8ec5f0', t: [[302, 178, 'cytochrome', 12], [302, 193, 'complex', 12]] },
  { id: 'pc', x: 390, y: 256, r: 19, fill: '#f8d866', t: [[390, 261, 'Pc', 14]] },
  { id: 'ps1', x: 430, y: 120, w: 100, h: 120, fill: '#b9e3c6', t: [[480, 232, 'PS I', 15]] },
  { id: 'ps1', x: 480, y: 182, r: 24, fill: '#f8d866', t: [[480, 187, 'P700', 13]] },
  { id: 'ps1', x: 522, y: 120, r: 13, fill: '#fff6cf', t: [[522, 101, 'primary acceptor', 11]] },
  { id: 'fd', x: 580, y: 112, r: 19, fill: '#f8d866', t: [[580, 117, 'Fd', 14]] },
  { id: 'red', x: 612, y: 104, w: 84, h: 56, fill: '#e3d9f3', t: [[654, 128, 'NADP⁺', 12], [654, 143, 'reductase', 12]] }
]
const ePaths = [
  { k: 'e1', d: 'M118 160 L142 132' },
  { k: 'e2', d: 'M166 116 Q205 108 212 160' },
  { k: 'e2', d: 'M236 184 L258 184' },
  { k: 'e2', d: 'M302 242 Q320 262 368 258' },
  { k: 'e5', d: 'M410 252 Q455 252 474 210' },
  { k: 'e3', d: 'M488 160 L512 132' },
  { k: 'e4', d: 'M536 116 L558 114' },
  { k: 'e4', d: 'M600 116 L608 124' },
  { k: 'ec', d: 'M536 116 L558 114' },
  { k: 'ec', d: 'M572 92 C548 40 330 46 312 116' },
  { k: 'ec2', d: 'M302 242 Q320 262 368 258' }
]
const hPos = [[180, 290], [230, 320], [290, 300], [420, 320], [470, 300], [540, 330], [600, 300], [660, 320], [700, 290], [250, 350], [560, 360], [640, 355]]

const modes = {
  non: {
    label: 'Noncyclic',
    off: [],
    products: ['ATP', 'NADPH', 'O₂ (by-product)'],
    steps: [
      { show: [], hl: [], note: '<b>Noncyclic photophosphorylation</b> (linear electron flow) uses <b>both PS II and PS I</b>, and needs <b>light energy and water</b>. It happens on the <b>thylakoid membrane</b>. Press Start.' },
      { show: ['L2'], hl: ['ps2'], note: '<b>Light energy (photon)</b> is absorbed by pigment molecules of <b>PS II</b> and passed from one pigment to another until it reaches the reaction centre, <b>chlorophyll a P680</b>.' },
      { show: ['L2', 'e1'], hl: ['ps2'], note: 'Electrons of P680 become <b>photoexcited</b> and are transferred to the <b>primary electron acceptor</b>. P680 becomes electron deficient (<b>P680⁺</b>).' },
      { show: ['L2', 'e1', 'water', 'hlumen'], hl: ['ps2'], note: '<b>Photolysis of water</b>: H₂O → 2H⁺ + 2e⁻ + ½O₂. The <b>electrons replace</b> those lost by P680; the <b>H⁺</b> stays in the thylakoid space; <b>O₂</b> is released as a by-product.' },
      { show: ['L2', 'e1', 'water', 'hlumen', 'e2', 'pump'], hl: ['pq', 'cyt', 'pc'], note: 'Photoexcited electrons pass from the primary acceptor along the <b>ETC: plastoquinone (Pq) → cytochrome complex → plastocyanin (Pc)</b>. Energy is released (exergonic), and H⁺ is pumped into the thylakoid space.' },
      { show: ['L2', 'e1', 'water', 'hlumen', 'e2', 'pump', 'atp'], hl: ['atp'], note: '<b>Chemiosmosis</b>: H⁺ flows back to the stroma through <b>ATP synthase</b>, which forms <b>ATP from ADP + Pi</b>.' },
      { show: ['L2', 'e1', 'water', 'hlumen', 'e2', 'pump', 'atp', 'L1', 'e3', 'e5'], hl: ['ps1'], note: 'At the same time, light is absorbed by <b>PS I</b> and reaches <b>P700</b>. Its electrons are photoexcited to the primary acceptor; P700 becomes <b>P700⁺</b>. Electrons from <b>P680 of PS II</b> (via Pc) replace them.' },
      { show: ['L2', 'e1', 'water', 'hlumen', 'e2', 'pump', 'atp', 'L1', 'e3', 'e5', 'e4', 'nadph'], hl: ['fd', 'red'], note: 'Electrons pass to <b>ferredoxin (Fd)</b>, then to <b>NADP⁺</b>. <b>NADP⁺ reductase</b> catalyses NADP⁺ + H⁺ + 2e⁻ → <b>NADPH</b>. Products: <b>ATP, NADPH</b> (for the Calvin cycle) and <b>O₂</b> (by-product).' }
    ]
  },
  cyc: {
    label: 'Cyclic',
    off: ['ps2', 'pq', 'red'],
    products: ['ATP only'],
    steps: [
      { show: [], hl: [], note: '<b>Cyclic photophosphorylation</b> (cyclic electron flow) uses <b>PS I only</b> and needs <b>light energy only</b>: no water is split, so <b>no O₂</b>, and <b>no NADPH</b>. Press Start.' },
      { show: ['L1', 'e3'], hl: ['ps1'], note: 'Light is absorbed by pigments of <b>PS I</b> and reaches <b>P700</b>. Its electron is photoexcited to the <b>primary electron acceptor</b>; P700 becomes <b>P700⁺</b>.' },
      { show: ['L1', 'e3', 'ec', 'ec2', 'pump', 'hlumen', 'atp'], hl: ['fd', 'cyt', 'pc', 'atp'], note: 'The electron passes along the ETC: <b>ferredoxin (Fd) → cytochrome complex → plastocyanin (Pc)</b>. Energy is released and used to form <b>ATP from ADP + Pi</b> by <b>chemiosmosis</b>.' },
      { show: ['L1', 'e3', 'ec', 'ec2', 'pump', 'hlumen', 'atp', 'e5'], hl: ['ps1'], note: 'From Pc the electron <b>returns to P700</b>, so the flow is a cycle. Product: <b>ATP only</b> (used in the Calvin cycle).' }
    ]
  }
}
const mode = ref('non')
const step = ref(0)
const last = computed(() => modes[mode.value].steps.length - 1)
const cur = computed(() => modes[mode.value].steps[step.value])
const has = (k) => cur.value.show.includes(k)
const hl = (id) => cur.value.hl.includes(id)
const dim = (id) => modes[mode.value].off.includes(id)
function setMode(k) { mode.value = k; step.value = 0 }
</script>

<style scoped>
.lr-scroll { overflow-x: auto; }
.lr-scroll svg { display: block; width: 100%; min-width: 560px; }
.lr-sep { width: 1px; align-self: stretch; margin: 0 4px; background: var(--rule); }
.lr-count { align-self: center; font-size: 14px; color: var(--muted); }
.lr-cx { transition: opacity 0.3s ease; }
.lr-cx.is-dim { opacity: 0.25; }
.lr-cx.is-hl :is(rect, circle) { stroke: var(--c, var(--vp-c-brand-1)); stroke-width: 4; }
.lr-fade { animation: lr-in 0.35s ease both; }
@keyframes lr-in { from { opacity: 0; } to { opacity: 1; } }
@media (prefers-reduced-motion: reduce) { .lr-fade { animation: none; } .lr-cx { transition: none; } }
.dg__body text.lr-in { fill: #1d2b44; }
.dg__body text.lr-light { fill: #b07f00; }
.dark .dg__body text.lr-light { fill: #f3c33c; }
.dg__body text.lr-out { fill: var(--c, var(--vp-c-brand-1)); }
.lr-hflow { stroke: var(--c, var(--vp-c-brand-1)); }
.vp-doc .lr-products, .lr-products { display: flex; flex-wrap: wrap; align-items: center; gap: 6px; margin: 8px 0 0; font-size: 15px; }
.lr-products b { background: none; padding: 0; }
.lr-tok { padding: 1px 10px; font-family: var(--font-hand); font-weight: 700; border: 2px solid var(--ink); border-radius: 999px; background: #bfe3c9; color: #1d2b44; }
</style>
