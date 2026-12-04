<template>
  <DiagramFrame title="Absorption spectrum" :caption="caption">
    <template #controls>
      <button v-for="(p, k) in pigments" :key="k" class="dg-btn" :class="{ 'is-on': on[k] }" :aria-pressed="on[k]" @click="on[k] = !on[k]">
        <span class="as-key" :style="{ background: p.color }"></span>{{ p.label }}
      </button>
    </template>
    <svg viewBox="0 0 640 330" role="img" aria-label="Absorption of light by chlorophyll a, chlorophyll b and carotenoids against wavelength">
      <defs>
        <marker id="as-axis" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 Z" fill="var(--ink)" /></marker>
        <linearGradient id="as-rainbow" x1="0" x2="1">
          <stop offset="0" stop-color="#7b3fe4" />
          <stop offset="0.2" stop-color="#3b5bff" />
          <stop offset="0.33" stop-color="#14a9d8" />
          <stop offset="0.45" stop-color="#2fb34a" />
          <stop offset="0.62" stop-color="#e7d532" />
          <stop offset="0.75" stop-color="#f29a2e" />
          <stop offset="1" stop-color="#d9302c" />
        </linearGradient>
      </defs>

      <!-- the green gap -->
      <rect :x="X(500)" y="30" :width="X(600) - X(500)" height="220" class="as-gap" />
      <text :x="(X(500) + X(600)) / 2" y="112" text-anchor="middle" font-size="15" font-weight="700">green: least absorbed</text>
      <text :x="(X(500) + X(600)) / 2" y="130" text-anchor="middle" font-size="13">(reflected, so leaves look green)</text>

      <!-- axes -->
      <line :x1="X(400)" y1="250" :x2="X(700) + 18" y2="250" stroke="var(--ink)" stroke-width="2" marker-end="url(#as-axis)" />
      <line :x1="X(400)" y1="250" :x2="X(400)" y2="20" stroke="var(--ink)" stroke-width="2" marker-end="url(#as-axis)" />
      <text x="26" y="140" text-anchor="middle" font-size="15" transform="rotate(-90 26 140)">Absorption of light</text>
      <!-- visible spectrum strip on the x axis -->
      <rect :x="X(400)" y="256" :width="X(700) - X(400)" height="14" rx="3" fill="url(#as-rainbow)" stroke="var(--ink)" stroke-width="1.5" />
      <g v-for="w in [400, 500, 600, 700]" :key="w">
        <text :x="X(w)" y="290" text-anchor="middle" font-size="14">{{ w }}</text>
      </g>
      <text :x="(X(400) + X(700)) / 2" y="316" text-anchor="middle" font-size="15">Wavelength of light (nm)</text>
      <text :x="X(440)" y="242" text-anchor="middle" font-size="13" font-weight="700">blue</text>
      <text :x="X(665)" y="242" text-anchor="middle" font-size="13" font-weight="700">red</text>

      <!-- curves -->
      <g v-for="(p, k) in pigments" :key="k">
        <Transition name="dg-fade">
          <g v-if="on[k]">
            <path :d="path(p.peaks)" fill="none" :stroke="p.color" stroke-width="3.5" stroke-linejoin="round" />
            <text :x="X(p.tag[0])" :y="Y(p.tag[1])" :text-anchor="p.anchor || 'start'" font-size="14" font-weight="700" :style="{ fill: p.color }" class="as-name">{{ p.label }}</text>
          </g>
        </Transition>
      </g>
    </svg>
  </DiagramFrame>
</template>

<script setup>
import { reactive, computed } from 'vue'
import DiagramFrame from './DiagramFrame.vue'

// Wavelength (nm) and absorption (0 to 1) to SVG coordinates.
const X = (w) => 70 + ((w - 400) / 300) * 520
const Y = (a) => 248 - a * 200

// Shapes follow the textbook graph: chlorophylls peak in blue and red, carotenoids in blue / blue-green.
const pigments = {
  a: { label: 'Chlorophyll a', color: '#1f8a4c', peaks: [[432, 0.72, 16], [410, 0.22, 20], [662, 0.72, 14], [615, 0.12, 25]], tag: [700, 0.86], anchor: 'end' },
  b: { label: 'Chlorophyll b', color: '#8bb31d', peaks: [[455, 0.78, 15], [432, 0.18, 20], [642, 0.5, 13], [600, 0.08, 25]], tag: [468, 0.93] },
  car: { label: 'Carotenoids', color: '#e07b1a', peaks: [[450, 0.45, 16], [480, 0.5, 14], [420, 0.18, 22]], tag: [503, 0.36] }
}
const on = reactive({ a: true, b: true, car: true })

function path(peaks) {
  let d = ''
  for (let w = 400; w <= 700; w += 3) {
    let a = 0.02
    for (const [c, h, s] of peaks) a += h * Math.exp(-((w - c) ** 2) / (2 * s * s))
    d += `${w === 400 ? 'M' : ' L'}${X(w).toFixed(1)} ${Y(Math.min(a, 1)).toFixed(1)}`
  }
  return d
}

const caption = computed(() => {
  const n = Object.values(on).filter(Boolean).length
  if (!n) return 'Switch on a pigment to see its absorption spectrum.'
  return '<b>Chlorophyll a and b</b> absorb most in <b>blue and red</b> light and least in <b>green</b>. <b>Carotenoids</b> absorb in the <b>blue and blue-green</b> region. Having several pigments widens the range of light the plant can use.'
})
</script>

<style scoped>
.as-gap { fill: color-mix(in srgb, #2fb34a 14%, transparent); stroke: #2fb34a; stroke-width: 1.5; stroke-dasharray: 5 4; }
.as-key { display: inline-block; width: 12px; height: 12px; margin-right: 6px; border: 1.5px solid var(--ink); border-radius: 3px; vertical-align: -1px; }
.dg__body text.as-name { paint-order: stroke; stroke: var(--box); stroke-width: 4px; }
</style>
