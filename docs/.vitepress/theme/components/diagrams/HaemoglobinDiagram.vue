<template>
  <DiagramFrame title="Haemoglobin: cooperative binding" :caption="caption">
    <template #controls>
      <button class="dg-btn is-on" :disabled="n === 4" @click="bind">+ Bind O₂ (lungs)</button>
      <button class="dg-btn" :disabled="n === 0" @click="release">− Release O₂ (tissues)</button>
    </template>
    <div class="hb-scroll">
      <svg viewBox="0 0 640 300" role="img" :aria-label="`Haemoglobin with ${n} of 4 oxygen molecules bound`">
        <!-- the molecule: 2 α + 2 β subunits, each with a haem group -->
        <g :transform="`rotate(${n * 2.5} 190 150)`" class="hb-mol">
          <g v-for="(s, i) in subunits" :key="i" :transform="`rotate(${bound[i] ? 0 : n * 4} ${s.x} ${s.y})`" class="hb-sub">
            <ellipse :cx="s.x" :cy="s.y" :rx="64" :ry="48" :class="s.cls" />
            <text :x="s.x + s.lx" :y="s.y + s.ly" text-anchor="middle" font-size="16" font-weight="700" class="hb-in">{{ s.name }}</text>
            <!-- haem: porphyrin ring with iron -->
            <g>
              <rect :x="s.x - 14" :y="s.y - 14" width="28" height="28" rx="5" class="hb-haem" :transform="`rotate(45 ${s.x} ${s.y})`" />
              <text :x="s.x" :y="s.y + 5" text-anchor="middle" font-size="12" font-weight="700" class="hb-fe">Fe</text>
            </g>
            <Transition name="dg-fade">
              <g v-if="bound[i]">
                <circle :cx="s.x + s.ox" :cy="s.y + s.oy" r="9" class="hb-o" />
                <circle :cx="s.x + s.ox + (s.ox > 0 ? 14 : -14)" :cy="s.y + s.oy" r="9" class="hb-o" />
                <text :x="s.x + s.ox + (s.ox > 0 ? 7 : -7)" :y="s.y + s.oy + 26" text-anchor="middle" font-size="12" font-weight="700">O₂</text>
              </g>
            </Transition>
          </g>
        </g>

        <!-- read-out -->
        <g class="hb-panel">
          <text x="400" y="52" font-size="17" font-weight="700">O₂ bound: {{ n }} / 4</text>
          <text x="400" y="80" font-size="14">{{ n === 0 ? 'haemoglobin (Hb)' : n === 4 ? 'oxyhaemoglobin (HbO₂): fully saturated' : 'partly saturated' }}</text>

          <text x="400" y="126" font-size="15" font-weight="700">Affinity of the empty</text>
          <text x="400" y="145" font-size="15" font-weight="700">subunits for O₂</text>
          <rect x="400" y="160" width="200" height="22" rx="6" class="hb-meter" />
          <rect x="400" y="160" :width="n === 4 ? 0 : 50 + n * 50" height="22" rx="6" class="hb-fill" />
          <text x="400" y="202" font-size="13">{{ n === 4 ? 'no empty sites left' : ['low', 'higher', 'higher still', 'highest'][n] }}</text>

          <text x="400" y="252" font-size="16" font-weight="700">Hb + 4O₂ ⇌ HbO₂</text>
          <text x="400" y="274" font-size="13">binds loosely and reversibly</text>
        </g>
      </svg>
    </div>
  </DiagramFrame>
</template>

<script setup>
import { ref, reactive, computed } from 'vue'
import DiagramFrame from './DiagramFrame.vue'

const subunits = [
  { name: 'β', x: 128, y: 96, cls: 'is-b', lx: -34, ly: -14, ox: -40, oy: 26 },
  { name: 'β', x: 252, y: 96, cls: 'is-b', lx: 34, ly: -14, ox: 30, oy: 26 },
  { name: 'α', x: 128, y: 204, cls: 'is-a', lx: -34, ly: 26, ox: -40, oy: -26 },
  { name: 'α', x: 252, y: 204, cls: 'is-a', lx: 34, ly: 26, ox: 30, oy: -26 }
]
const order = [2, 1, 3, 0] // which subunit gets the next O₂
const bound = reactive([false, false, false, false])
const n = computed(() => bound.filter(Boolean).length)
const last = ref(null)

function bind() {
  if (n.value === 4) return
  bound[order[n.value]] = true
  last.value = 'bind'
}
function release() {
  if (n.value === 0) return
  bound[order[n.value - 1]] = false
  last.value = 'release'
}

const caption = computed(() => {
  if (last.value === null) return 'Haemoglobin is a <b>conjugated protein</b> (globin + haem) with <b>4 polypeptide chains: 2 α and 2 β</b> (quaternary structure). Each chain has a <b>haem group</b>: a porphyrin ring with an <b>iron atom</b>. Each iron binds <b>one O₂</b>, so one Hb carries <b>4 O₂</b>. Press <b>Bind O₂</b>.'
  if (n.value === 4) return 'All 4 sites are filled: <b>oxyhaemoglobin</b>. This happens at the <b>lungs</b>, where P<sub>O₂</sub> is high and Hb has a <b>high affinity</b> for O₂ (up to 98% saturated).'
  if (last.value === 'bind') return 'When <b>one O₂ binds</b> to one subunit, it <b>induces the remaining subunits to change shape slightly</b>, <b>increasing their affinity</b> for oxygen, so the next O₂ binds more easily. This is <b>cooperative binding</b>.'
  if (n.value === 0) return 'All 4 O₂ released. At the <b>respiring tissues</b> P<sub>O₂</sub> is low, so <b>oxyhaemoglobin dissociates to release oxygen</b> to the cells.'
  return 'When <b>one O₂ is released</b> from one subunit, it <b>induces the other subunits to change shape slightly</b>, <b>reducing their affinity</b> for oxygen, so the rest are released more easily.'
})
</script>

<style scoped>
.hb-scroll { overflow-x: auto; }
.hb-scroll svg { display: block; width: 100%; min-width: 480px; }
.hb-sub, .hb-mol { transition: transform 0.5s ease; }
.hb-sub ellipse { stroke: var(--ink); stroke-width: 2.5; }
.is-a { fill: #f6b6c8; }
.is-b { fill: #eab25a; }
.hb-haem { fill: #e04a3c; stroke: var(--ink); stroke-width: 2; }
.dg__body text.hb-fe { fill: #fff; }
.dg__body text.hb-in { fill: #1d2b44; }
.hb-o { fill: #4a8fe0; stroke: var(--ink); stroke-width: 2; }
.hb-meter { fill: var(--box); stroke: var(--ink); stroke-width: 2; }
.hb-fill { fill: var(--c, var(--vp-c-brand-1)); transition: width 0.5s ease; }
@media (prefers-reduced-motion: reduce) { .hb-sub, .hb-mol, .hb-fill { transition: none; } }
</style>
