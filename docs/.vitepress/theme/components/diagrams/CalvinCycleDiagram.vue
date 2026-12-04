<template>
  <DiagramFrame title="Calvin cycle (stroma)" :caption="caption">
    <template #controls>
      <button v-for="(p, k) in phases" :key="k" class="dg-btn" :class="{ 'is-on': phase === k }" :aria-pressed="phase === k" @click="phase = phase === k ? null : k">{{ p.label }}</button>
      <span class="cc-sep"></span>
      <button class="dg-btn" :class="{ 'is-on': k === 1 }" :aria-pressed="k === 1" @click="k = 1">1 G3P (3 turns)</button>
      <button class="dg-btn" :class="{ 'is-on': k === 2 }" :aria-pressed="k === 2" @click="k = 2">1 glucose (6 turns)</button>
    </template>
    <div class="cc-scroll">
      <svg viewBox="0 0 720 470" role="img" :aria-label="'Calvin cycle, numbers for ' + (k === 1 ? 'one G3P' : 'one glucose')">
        <defs>
          <marker id="cc-a" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0 L10 5 L0 10 Z" fill="var(--ink)" /></marker>
        </defs>

        <!-- arcs of the cycle, coloured by phase -->
        <path v-for="(a, i) in arcs" :key="'a' + i" :d="a.d" fill="none" stroke="var(--ink)" stroke-width="3" marker-end="url(#cc-a)" :class="['cc-arc', dimCls(a.ph)]" />

        <!-- phase names inside the circle -->
        <text v-for="(p, key) in phases" :key="key" :x="p.at[0]" :y="p.at[1]" text-anchor="middle" font-size="15" font-weight="700" :class="['cc-ph', dimCls(key)]">
          <tspan v-for="(l, i) in p.lines" :key="i" :x="p.at[0]" :dy="i ? 17 : 0">{{ l }}</tspan>
        </text>

        <!-- molecules -->
        <g v-for="(n, i) in nodes" :key="'n' + i" :class="dimCls(n.ph)">
          <rect :x="n.x - n.w / 2" :y="n.y - 24" :width="n.w" height="48" rx="8" class="cc-box" :class="{ 'is-g3p': n.g3p }" />
          <text :x="n.x" :y="n.y - 4" text-anchor="middle" font-size="14" font-weight="700" class="cc-in">{{ n.t() }}</text>
          <text :x="n.x" :y="n.y + 14" text-anchor="middle" font-size="12" class="cc-in">{{ n.s }}</text>
        </g>

        <!-- inputs and outputs -->
        <g v-for="(o, i) in ios" :key="'o' + i" :class="dimCls(o.ph)">
          <line :x1="o.from[0]" :y1="o.from[1]" :x2="o.to[0]" :y2="o.to[1]" stroke="var(--ink)" stroke-width="2.5" marker-end="url(#cc-a)" :class="o.cls" />
          <text :x="o.at[0]" :y="o.at[1]" :text-anchor="o.anchor" font-size="15" font-weight="700" :class="o.cls === 'cc-outl' ? 'cc-out' : ''">
            <tspan v-for="(l, j) in o.lines()" :key="j" :x="o.at[0]" :dy="j ? 18 : 0" :font-size="j ? 13 : 15" :font-weight="j ? 400 : 700">{{ l }}</tspan>
          </text>
        </g>
      </svg>
    </div>
  </DiagramFrame>
</template>

<script setup>
import { ref, computed } from 'vue'
import DiagramFrame from './DiagramFrame.vue'

const CX = 360, CY = 230, R = 150
const pt = (deg, r = R) => [CX + r * Math.cos((deg * Math.PI) / 180), CY + r * Math.sin((deg * Math.PI) / 180)]
function arc(a, b) {
  const [x1, y1] = pt(a), [x2, y2] = pt(b)
  return `M${x1.toFixed(1)} ${y1.toFixed(1)} A${R} ${R} 0 0 1 ${x2.toFixed(1)} ${y2.toFixed(1)}`
}

const k = ref(1) // 1 = per G3P (3 turns), 2 = per glucose (6 turns)
const phase = ref(null)
const dimCls = (ph) => (phase.value && ph !== phase.value ? 'cc-dim' : '')

const phases = {
  fix: { label: 'Phase 1: Carbon fixation', at: pt(-10, 95), lines: ['1  Carbon', 'fixation'] },
  red: { label: 'Phase 2: Reduction', at: pt(90, 95), lines: ['2  Reduction'] },
  reg: { label: 'Phase 3: Regeneration of RuBP', at: pt(190, 95), lines: ['3  Regeneration', 'of RuBP'] }
}

const at = (d) => pt(d)
const nodes = [
  { x: at(-90)[0], y: at(-90)[1], w: 150, ph: 'reg', t: () => `${3 * k.value} RuBP`, s: '(5C) CO₂ acceptor' },
  { x: at(-30)[0], y: at(-30)[1], w: 150, ph: 'fix', t: () => `${3 * k.value} unstable 6C`, s: 'intermediate' },
  { x: at(30)[0], y: at(30)[1], w: 170, ph: 'fix', t: () => `${6 * k.value} 3-phosphoglycerate`, s: '(3C)' },
  { x: at(90)[0], y: at(90)[1], w: 214, ph: 'red', t: () => `${6 * k.value} 1,3-bisphosphoglycerate`, s: '(3C)' },
  { x: at(150)[0], y: at(150)[1], w: 130, ph: 'red', g3p: true, t: () => `${6 * k.value} G3P`, s: '(3C)' },
  { x: at(210)[0], y: at(210)[1], w: 130, ph: 'reg', g3p: true, t: () => `${5 * k.value} G3P`, s: 'stay in the cycle' }
]
const arcs = [
  { d: arc(-90 + 20, -30 - 17), ph: 'fix' },
  { d: arc(-30 + 13, 30 - 13), ph: 'fix' },
  { d: arc(30 + 16, 90 - 22), ph: 'red' },
  { d: arc(90 + 22, 150 - 16), ph: 'red' },
  { d: arc(150 + 13, 210 - 13), ph: 'reg' },
  { d: arc(210 + 17, 270 - 20), ph: 'reg' }
]
const ios = [
  { ph: 'fix', from: pt(-62, 230), to: pt(-62, 158), at: [pt(-62, 240)[0] + 6, pt(-62, 240)[1] - 6], anchor: 'start', lines: () => [`${3 * k.value} CO₂ in`, 'enzyme: rubisco'] },
  { ph: 'red', from: pt(46, 232), to: pt(46, 156), at: [pt(46, 240)[0] + 6, pt(46, 240)[1] + 8], anchor: 'start', lines: () => [`${6 * k.value} ATP → ${6 * k.value} ADP`, 'phosphorylation'] },
  { ph: 'red', from: pt(134, 232), to: pt(134, 156), at: [pt(134, 240)[0] - 6, pt(134, 240)[1] + 8], anchor: 'end', lines: () => [`${6 * k.value} NADPH → ${6 * k.value} NADP⁺`, `reduction; ${6 * k.value} Pi removed`] },
  { ph: 'red', from: pt(165, 212), to: pt(165, 290), at: [16, 356], anchor: 'start', cls: 'cc-outl', lines: () => [k.value === 1 ? '1 G3P out' : '2 G3P out → 1 glucose', 'to make glucose / organic compounds'] },
  { ph: 'reg', from: pt(242, 232), to: pt(242, 158), at: [pt(242, 240)[0] - 6, pt(242, 240)[1] - 6], anchor: 'end', lines: () => [`${3 * k.value} ATP → ${3 * k.value} ADP`, 'phosphorylation'] }
]

const caption = computed(() => {
  const n = k.value
  const sum = `Total for <b>${n === 1 ? '1 G3P' : '1 glucose'}</b>: <b>${3 * n} CO₂, ${9 * n} ATP, ${6 * n} NADPH</b> and <b>${3 * n} turns</b>.`
  if (phase.value === 'fix') return `<b>Carbon fixation</b>: ${3 * n} CO₂ (one at a time) attach to ${3 * n} <b>RuBP (5C)</b>, catalysed by <b>rubisco</b>, forming ${3 * n} unstable 6C intermediates that split into <b>${6 * n} 3-phosphoglycerate (3C)</b>.`
  if (phase.value === 'red') return `<b>Reduction</b>: ${6 * n} 3-phosphoglycerate are <b>phosphorylated by ${6 * n} ATP</b> to 1,3-bisphosphoglycerate, then <b>reduced by ${6 * n} NADPH</b> (${6 * n} Pi removed) to <b>${6 * n} G3P</b>. ${n === 1 ? '1 G3P leaves' : '2 G3P leave'} the cycle; NADP⁺ and ADP go back to the thylakoids.`
  if (phase.value === 'reg') return `<b>Regeneration of RuBP</b>: in a complex series of reactions, <b>${5 * n} G3P (3C)</b> are rearranged into <b>${3 * n} RuBP (5C)</b>, using <b>${3 * n} ATP</b>. RuBP is ready for more CO₂.`
  return `Pick a phase to read about it. ${sum}`
})
</script>

<style scoped>
.cc-scroll { overflow-x: auto; }
.cc-scroll svg { min-width: 560px; }
.cc-sep { width: 1px; align-self: stretch; margin: 0 4px; background: var(--rule); }
.cc-box { fill: #fff6cf; stroke: var(--ink); stroke-width: 2.5; }
.cc-box.is-g3p { fill: #bfe3c9; }
.dg__body text.cc-in { fill: #1d2b44; }
.dg__body text.cc-ph, .dg__body text.cc-c { fill: var(--c, var(--vp-c-brand-1)); }
.dg__body .cc-out { fill: var(--c, var(--vp-c-brand-1)); }
.cc-outl { stroke: var(--c, var(--vp-c-brand-1)); stroke-width: 3.5; }
.cc-dim { opacity: 0.25; transition: opacity 0.3s ease; }
g, .cc-arc, .cc-ph { transition: opacity 0.3s ease; }
@media (prefers-reduced-motion: reduce) { g, .cc-arc, .cc-ph, .cc-dim { transition: none; } }
</style>
