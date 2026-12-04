<template>
  <DiagramFrame title="C3, C4 and CAM carbon fixation" :caption="caption">
    <template #controls>
      <button v-for="(m, k) in modes" :key="k" class="dg-btn" :class="{ 'is-on': mode === k }" :aria-pressed="mode === k" @click="mode = k">{{ m.label }}</button>
      <template v-if="mode === 'c3'">
        <span class="cf-sep"></span>
        <button class="dg-btn" :class="{ 'is-on': hot }" :aria-pressed="hot" @click="hot = !hot">Hot, dry day</button>
      </template>
    </template>
    <div class="cf-scroll">
      <svg viewBox="0 0 760 380" role="img" :aria-label="cur.aria">
        <defs>
          <marker id="cf-a" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0 L10 5 L0 10 Z" fill="var(--ink)" /></marker>
          <marker id="cf-r" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0 L10 5 L0 10 Z" fill="#c0392b" /></marker>
        </defs>
        <Transition name="dg-fade" mode="out-in">
          <g :key="mode">
            <g v-for="r in cur.regions" :key="r.label">
              <rect :x="r.x" :y="r.y" :width="r.w" :height="r.h" rx="14" class="cf-region" :class="r.cls" />
              <text :x="r.x + r.w / 2" :y="r.y + 26" text-anchor="middle" font-size="17" font-weight="700">{{ r.label }}</text>
            </g>
            <g v-for="(a, i) in vis(cur.arrows)" :key="'a' + i">
              <path :d="a.d" fill="none" :stroke="a.red ? '#c0392b' : 'var(--ink)'" stroke-width="3" :stroke-dasharray="a.dash ? '7 5' : null" :marker-end="a.red ? 'url(#cf-r)' : 'url(#cf-a)'" />
              <text v-for="(l, j) in a.labels || []" :key="j" :x="l[0]" :y="l[1]" :text-anchor="l[3] || 'middle'" font-size="14" :font-weight="l[4] ? 700 : 400" :class="{ 'cf-it': !l[4] }">{{ l[2] }}</text>
            </g>
            <g v-for="c in cur.circles || []" :key="c.t">
              <circle :cx="c.x" :cy="c.y" :r="c.r" class="cf-cycle" />
              <text :x="c.x" :y="c.y - 4" text-anchor="middle" font-size="15" font-weight="700" class="cf-in">{{ c.t }}</text>
              <text :x="c.x" :y="c.y + 15" text-anchor="middle" font-size="12" class="cf-in">{{ c.s }}</text>
            </g>
            <g v-for="n in vis(cur.nodes)" :key="n.t + n.x">
              <rect :x="n.x - n.w / 2" :y="n.y - 23" :width="n.w" height="46" rx="8" class="cf-box" :class="n.cls" />
              <text :x="n.x" :y="n.s ? n.y - 3 : n.y + 6" text-anchor="middle" font-size="16" font-weight="700" class="cf-in">{{ n.t }}</text>
              <text v-if="n.s" :x="n.x" :y="n.y + 15" text-anchor="middle" font-size="12.5" class="cf-in">{{ hot && n.hotS ? n.hotS : n.s }}</text>
            </g>
            <text v-for="(t, i) in cur.notes || []" :key="'t' + i" :x="t[0]" :y="t[1]" text-anchor="middle" font-size="14" class="cf-it">{{ t[2] }}</text>
          </g>
        </Transition>
      </svg>
    </div>
  </DiagramFrame>
</template>

<script setup>
import { ref, computed } from 'vue'
import DiagramFrame from './DiagramFrame.vue'

const mode = ref('c4')
const hot = ref(false)
const vis = (list) => (list || []).filter((x) => !x.hot || hot.value)

// C4 and CAM use the same route (PEP → oxaloacetate → malate → CO₂ + pyruvate → PEP);
// only where (two cells) or when (night / day) the two fixations happen differs.
function route(o) {
  return {
    regions: o.regions,
    nodes: [
      { x: 45, y: 205, w: 58, t: 'CO₂', s: o.co2s },
      { x: 130, y: 300, w: 110, t: 'PEP', s: '(3C)' },
      { x: 130, y: 110, w: 140, t: 'Oxaloacetate', s: '(4C)' },
      { x: 290, y: 110, w: o.mal1w, t: 'Malate', s: o.mal1s, cls: 'is-4c' },
      { x: 470, y: 110, w: 100, t: 'Malate', s: '(4C)', cls: 'is-4c' },
      { x: 650, y: 110, w: 70, t: 'CO₂' },
      { x: 470, y: 300, w: 110, t: 'Pyruvate', s: '(3C)' }
    ],
    circles: [{ x: 650, y: 230, r: 52, t: 'Calvin cycle', s: 'rubisco + RuBP' }],
    arrows: [
      { d: 'M74 205 L126 205' },
      { d: 'M130 277 L130 135', labels: [[142, 204, 'PEP carboxylase', 'start'], [142, 222, '1st fixation', 'start', true]] },
      { d: 'M200 110 L' + (290 - o.mal1w / 2 - 3) + ' 110', labels: [[(200 + 290 - o.mal1w / 2) / 2, 80, 'NADPH']] },
      { d: 'M' + (290 + o.mal1w / 2) + ' 110 L417 110', labels: [[380, 80, o.cross]], dash: true },
      { d: 'M520 110 L612 110', labels: [[566, 80, 'CO₂ removed']] },
      { d: 'M470 133 L470 274' },
      { d: 'M650 133 L650 176', labels: [[660, 162, '2nd fixation', 'start', true]] },
      { d: 'M650 282 L650 318', labels: [[650, 340, 'G3P → glucose', 'middle', true]] },
      { d: 'M415 300 L188 300', labels: [[300, 288, 'ATP'], [300, 320, o.back]], dash: true }
    ]
  }
}

const modes = {
  c3: {
    label: 'C3',
    aria: 'C3: carbon dioxide fixed directly by rubisco in the Calvin cycle in mesophyll cells',
    regions: [{ x: 10, y: 30, w: 740, h: 335, label: 'Mesophyll cell (C3 plant)', cls: 'is-meso' }],
    nodes: [
      { x: 80, y: 150, w: 90, t: 'CO₂', s: 'from air', hotS: 'low' },
      { x: 470, y: 150, w: 90, t: 'G3P', s: '(3C)' },
      { x: 640, y: 150, w: 120, t: 'Glucose' },
      { x: 80, y: 290, w: 90, t: 'O₂', s: 'builds up', hot: true, cls: 'is-bad' },
      { x: 470, y: 290, w: 160, t: 'Phosphoglycolate', s: '(2C)', hot: true, cls: 'is-bad' },
      { x: 655, y: 290, w: 150, t: 'CO₂ released', s: 'no ATP made', hot: true, cls: 'is-bad' }
    ],
    circles: [{ x: 270, y: 150, r: 62, t: 'Calvin cycle', s: 'rubisco + RuBP' }],
    notes: [[270, 76, 'first product: 3-phosphoglycerate (3C)']],
    arrows: [
      { d: 'M126 150 L204 150' },
      { d: 'M333 150 L421 150' },
      { d: 'M516 150 L576 150' },
      { hot: true, red: true, d: 'M126 290 Q210 290 226 198', labels: [[150, 336, 'rubisco binds O₂', 'start', true]] },
      { hot: true, red: true, d: 'M316 192 L388 268' },
      { hot: true, red: true, d: 'M551 290 L576 290' }
    ]
  },
  c4: {
    label: 'C4 (space)',
    aria: 'C4: PEP carboxylase fixes CO2 in mesophyll cells into oxaloacetate and malate; malate moves to bundle-sheath cells and releases CO2 to the Calvin cycle',
    ...route({
      regions: [
        { x: 10, y: 30, w: 360, h: 335, label: 'Mesophyll cell', cls: 'is-meso' },
        { x: 390, y: 30, w: 360, h: 335, label: 'Bundle-sheath cell', cls: 'is-bundle' }
      ],
      co2s: 'air', mal1w: 100, mal1s: '(4C)', cross: 'plasmodesmata', back: 'plasmodesmata'
    })
  },
  cam: {
    label: 'CAM (time)',
    aria: 'CAM: at night PEP carboxylase fixes CO2 into malate stored in the vacuole; by day malate releases CO2 to the Calvin cycle, all in the same mesophyll cell',
    ...route({
      regions: [
        { x: 10, y: 30, w: 360, h: 335, label: 'Night: stomata open', cls: 'is-night' },
        { x: 390, y: 30, w: 360, h: 335, label: 'Day: stomata closed', cls: 'is-day' }
      ],
      co2s: 'air', mal1w: 130, mal1s: 'stored in vacuole', cross: 'next day', back: 'next night'
    })
  }
}
const cur = computed(() => modes[mode.value])

const caption = computed(() => {
  if (mode.value === 'c3') {
    return hot.value
      ? 'On a <b>hot, dry day</b> stomata close to save water, so CO₂ falls and O₂ builds up. <b>Rubisco binds O₂</b> instead of CO₂: <b>photorespiration</b>. RuBP gives <b>phosphoglycolate (2C)</b> and only one 3-phosphoglycerate; phosphoglycolate is broken down, releasing CO₂ with <b>no ATP made</b>, so photosynthetic products decrease.'
      : '<b>C3 plants</b> (rice, wheat, potato, soybean) fix CO₂ straight into the Calvin cycle with <b>rubisco</b>, in mesophyll cells. The first product is <b>3-phosphoglycerate (3C)</b>. Try <b>Hot, dry day</b>.'
  }
  if (mode.value === 'c4') {
    return '<b>C4 plants</b> (corn, sugarcane) separate the two fixations in <b>space</b>. In <b>mesophyll cells</b>, <b>PEP carboxylase</b> fixes CO₂ onto PEP, giving <b>oxaloacetate (4C)</b>, reduced to <b>malate</b> by NADPH. Malate moves through plasmodesmata to <b>bundle-sheath cells</b>, where it loses CO₂ to the <b>Calvin cycle</b>. Pyruvate returns and is turned back into PEP using ATP.'
  }
  return '<b>CAM plants</b> (cactus, pineapple) separate the two fixations in <b>time</b>, both in the <b>same mesophyll cell</b>. <b>At night</b> stomata open and PEP carboxylase fixes CO₂ into oxaloacetate, then <b>malate</b>, stored in the <b>vacuole</b>. <b>By day</b> stomata close to save water, and malate releases CO₂ to the <b>Calvin cycle</b>.'
})
</script>

<style scoped>
.cf-scroll { overflow-x: auto; }
.cf-scroll svg { display: block; width: 100%; min-width: 560px; }
.cf-sep { width: 1px; align-self: stretch; margin: 0 4px; background: var(--rule); }
.cf-region { stroke: var(--ink); stroke-width: 2; stroke-dasharray: 2 0; }
.cf-region.is-meso { fill: color-mix(in srgb, #2fb34a 10%, transparent); }
.cf-region.is-bundle { fill: color-mix(in srgb, #1a8aa0 12%, transparent); }
.cf-region.is-night { fill: color-mix(in srgb, #3b4f9e 16%, transparent); }
.cf-region.is-day { fill: color-mix(in srgb, #e7c532 18%, transparent); }
.cf-box { fill: #fff6cf; stroke: var(--ink); stroke-width: 2.5; }
.cf-box.is-4c { fill: #d7ecdf; }
.cf-box.is-bad { fill: #f8d4cf; }
.cf-cycle { fill: #bfe3c9; stroke: var(--ink); stroke-width: 2.5; }
.dg__body text.cf-in { fill: #1d2b44; }
.cf-it { font-style: italic; }
</style>
