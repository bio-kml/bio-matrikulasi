<template>
  <div v-if="enabled" class="study-highlighter">
    <!-- Color picker popover shown after a text selection -->
    <Transition name="sh-pop">
    <div
      v-if="popover.visible"
      class="sh-popover"
      :style="{ top: popover.top + 'px', left: popover.left + 'px' }"
      @mousedown.prevent
    >
      <button
        v-for="c in colors"
        :key="c.id"
        class="sh-swatch"
        :class="[`sh-swatch--${c.id}`, { 'is-current': popover.editId && popover.color === c.id }]"
        :title="popover.editId ? `Change to ${c.label}` : `Highlight (${c.label})`"
        :aria-label="popover.editId ? `Change to ${c.label}` : `Highlight (${c.label})`"
        @click="popover.editId ? recolor(popover.editId, c.id) : createHighlight(c.id)"
      ></button>
      <button
        v-if="popover.editId"
        class="sh-remove"
        title="Remove this highlight"
        @click="removeHighlight(popover.editId); hidePopover()"
      >
        <svg viewBox="0 0 24 24" fill="none" aria-hidden="true">
          <path d="M6 6l12 12M18 6L6 18" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" />
        </svg>
        Remove
      </button>
    </div>
    </Transition>

    <!-- Floating toggle button (always visible when enabled) -->
    <button
      class="sh-fab"
      :class="{ 'sh-fab--open': boardOpen }"
      :title="boardOpen ? 'Hide highlights' : 'Show highlights'"
      :aria-label="boardOpen ? 'Hide highlights' : 'Show highlights'"
      @click="boardOpen = !boardOpen"
    >
      <!-- highlighter / pen icon, swaps to a chevron when open -->
      <svg v-if="!boardOpen" class="sh-fab__icon" viewBox="0 0 24 24" fill="none" aria-hidden="true">
        <path d="M4 20h16" stroke="currentColor" stroke-width="2" stroke-linecap="round" />
        <path d="m15.5 4.5 4 4L10 18l-4 1 1-4 8.5-10.5Z" stroke="currentColor" stroke-width="2"
          stroke-linejoin="round" />
      </svg>
      <svg v-else class="sh-fab__icon" viewBox="0 0 24 24" fill="none" aria-hidden="true">
        <path d="m9 6 6 6-6 6" stroke="currentColor" stroke-width="2" stroke-linecap="round"
          stroke-linejoin="round" />
      </svg>
      <span v-if="!boardOpen && highlights.length" class="sh-fab__count">{{ highlights.length }}</span>
    </button>

    <!-- The numbered board panel -->
    <aside class="sh-board" :class="{ 'sh-board--open': boardOpen }" aria-label="Highlights board">
      <header class="sh-board__head">
        <div class="sh-board__heading">
          <h3 class="sh-board__title">Highlights</h3>
          <span v-if="highlights.length" class="sh-board__chip">{{ highlights.length }}</span>
        </div>
        <button
          v-if="highlights.length"
          class="sh-board__clear"
          title="Remove all highlights on this page"
          @click="clearAll"
        >Clear all</button>
      </header>

      <p v-if="!highlights.length" class="sh-board__empty">
        Select any text on this page, then pick a color to add a numbered highlight here. Click a highlight to change its color or remove it.
      </p>

      <ol v-else v-auto-animate="{ duration: 220 }" class="sh-board__list">
        <li
          v-for="(h, i) in highlights"
          :key="h.id"
          class="sh-board__item"
          :class="`sh-board__item--${h.color}`"
          @click="jumpTo(h)"
        >
          <span class="sh-board__num" :title="'Jump to highlight ' + (i + 1)">{{ i + 1 }}</span>
          <span class="sh-board__text">{{ h.label || h.quote }}</span>
          <button class="sh-board__del" title="Remove this highlight" aria-label="Remove highlight"
            @click.stop="removeHighlight(h.id)">
            <svg viewBox="0 0 24 24" fill="none" aria-hidden="true">
              <path d="M6 6l12 12M18 6L6 18" stroke="currentColor" stroke-width="2" stroke-linecap="round" />
            </svg>
          </button>
        </li>
      </ol>
    </aside>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onBeforeUnmount, nextTick, watch } from 'vue'
import { useData, useRoute } from 'vitepress'

const { frontmatter } = useData()
const route = useRoute()

// Desktop-only: text selection + the popover/board are unreliable and intrusive on
// touch screens, so the whole feature is disabled on phones/tablets and narrow windows.
const isDesktop = ref(true)
function checkDesktop() {
  if (typeof window === 'undefined') return
  const wideEnough = window.matchMedia('(min-width: 768px)').matches
  const finePointer = window.matchMedia('(hover: hover) and (pointer: fine)').matches
  isDesktop.value = wideEnough && finePointer
}

// Highlights need the CSS Custom Highlight API (all current browsers).
// Checked after mount so the server render and hydration agree.
const supported = ref(false)

// Opt-in per page via frontmatter `highlighter: true`, and only on desktop.
const enabled = computed(() => frontmatter.value.highlighter === true && isDesktop.value && supported.value)

const colors = [
  { id: 'yellow', label: 'Yellow' },
  { id: 'green', label: 'Green' },
  { id: 'pink', label: 'Pink' }
]

const boardOpen = ref(false)
const highlights = ref([])
const popover = ref({ visible: false, top: 0, left: 0, editId: null, color: null })

// The most recent selection captured on mouseup, held until a color is chosen.
let pendingSelection = null

const storageKey = computed(() => `cp115-highlights:${route.path}`)

// ---------- persistence ----------
function load() {
  if (typeof localStorage === 'undefined') return
  try {
    const raw = localStorage.getItem(storageKey.value)
    highlights.value = raw ? JSON.parse(raw) : []
    sortByPosition()
  } catch {
    highlights.value = []
  }
}

function save() {
  if (typeof localStorage === 'undefined') return
  try {
    localStorage.setItem(storageKey.value, JSON.stringify(highlights.value))
  } catch {
    /* storage full or blocked — ignore, in-memory state still works */
  }
}

// ---------- the content root we operate within ----------
function contentRoot() {
  return document.querySelector('.vp-doc') || document.querySelector('main')
}

// Highlights are painted with the CSS Custom Highlight API: the page DOM is never
// modified, so Vue components (tabs, quizzes, diagrams) can re-render freely without
// wiping highlights or getting confused by injected <mark> elements.

// Text inside these is not part of the highlightable text (it changes as diagrams
// animate, or is hidden duplicate text such as KaTeX's MathML).
const SKIP = 'svg, button, script, style, textarea, input, .katex-mathml, .study-highlighter, .dg'

// A flat index of the highlightable text nodes, with their offset in the joined text.
function buildIndex(root) {
  const nodes = []
  let text = ''
  const walker = document.createTreeWalker(root, NodeFilter.SHOW_TEXT, {
    acceptNode: (n) => (n.parentElement && n.parentElement.closest(SKIP) ? NodeFilter.FILTER_REJECT : NodeFilter.FILTER_ACCEPT)
  })
  let n
  while ((n = walker.nextNode())) {
    nodes.push({ node: n, start: text.length })
    text += n.data
  }
  return { nodes, text }
}

// ---------- capturing a selection ----------
// Words the notes already mark in highlighter (bold keywords, definitions).
const PRE = 'strong, b, .ui-def__text'

function showPopoverAt(rect, extra) {
  const w = extra.editId ? 200 : 104
  popover.value = {
    visible: true,
    top: Math.max(8, rect.top - 46),
    left: Math.min(window.innerWidth - w - 8, Math.max(8, rect.left + rect.width / 2 - w / 2)),
    editId: null,
    color: null,
    ...extra
  }
}

// Index offset of the point the user clicked on, or -1.
function offsetAtPoint(index, x, y) {
  let node = null
  let off = 0
  if (document.caretPositionFromPoint) {
    const pos = document.caretPositionFromPoint(x, y)
    if (pos) { node = pos.offsetNode; off = pos.offset }
  } else if (document.caretRangeFromPoint) {
    const r = document.caretRangeFromPoint(x, y)
    if (r) { node = r.startContainer; off = r.startOffset }
  }
  const hit = node && index.nodes.find((n) => n.node === node)
  return hit ? hit.start + off : -1
}

// A plain click on one of the student's own highlights opens the edit bar.
function onClick(e) {
  const root = contentRoot()
  if (!root || !root.contains(e.target) || e.target.closest('a, button, input, [role="tab"]')) return false
  const index = buildIndex(root)
  const at = offsetAtPoint(index, e.clientX, e.clientY)
  if (at === -1) return false
  for (const h of highlights.value) {
    const start = locate(index.text, h)
    if (start === -1 || at < start || at > start + h.quote.length) continue
    const ranges = rangesFor(index, start, start + h.quote.length)
    const rect = ranges.map((r) => r.getBoundingClientRect()).find((r) => r.width && e.clientY >= r.top - 4 && e.clientY <= r.bottom + 4) || ranges[0].getBoundingClientRect()
    showPopoverAt({ top: rect.top, left: e.clientX, width: 0 }, { editId: h.id, color: h.color })
    return true
  }
  return false
}

function onMouseUp(e) {
  if (!enabled.value) return
  // Ignore clicks inside our own UI
  if (e.target.closest && e.target.closest('.study-highlighter')) return

  const sel = window.getSelection()
  if (!sel || sel.isCollapsed || sel.toString().trim().length < 2) {
    if (!onClick(e)) hidePopover()
    return
  }
  const range = sel.getRangeAt(0)
  const root = contentRoot()
  if (!root || !root.contains(range.commonAncestorContainer)) {
    hidePopover()
    return
  }

  // Map the selection onto the text index.
  const { nodes, text } = buildIndex(root)
  let start = -1
  let end = -1
  let allPre = true
  for (const { node, start: off } of nodes) {
    if (!range.intersectsNode(node)) continue
    const s = node === range.startContainer ? range.startOffset : 0
    const t = node === range.endContainer ? range.endOffset : node.data.length
    if (t <= s) continue
    if (start === -1) start = off + s
    end = off + t
    if (node.data.slice(s, t).trim() && !node.parentElement.closest(PRE)) allPre = false
  }
  // Nothing to highlight, or only words the notes already highlight.
  if (start === -1 || end <= start || !text.slice(start, end).trim() || allPre) {
    hidePopover()
    return
  }
  pendingSelection = {
    quote: text.slice(start, end),
    start,
    prefix: text.slice(Math.max(0, start - 32), start),
    suffix: text.slice(end, end + 32)
  }
  showPopoverAt(range.getBoundingClientRect(), {})
}

function hidePopover() {
  popover.value.visible = false
  popover.value.editId = null
  pendingSelection = null
}

function recolor(id, color) {
  const h = highlights.value.find((x) => x.id === id)
  if (h) h.color = color
  save()
  paint()
  hidePopover()
}

// ---------- creating / restoring highlights ----------
// Highlights are kept sorted by their position in the page (`start` offset),
// so their displayed number always reflects top-to-bottom document order.
function sortByPosition() {
  highlights.value.sort((a, b) => a.start - b.start)
}

function createHighlight(color) {
  if (!pendingSelection) return
  highlights.value.push({
    id: `${Date.now()}-${Math.random().toString(36).slice(2, 7)}`,
    color,
    quote: pendingSelection.quote,
    label: pendingSelection.quote.replace(/\s+/g, ' ').trim(),
    start: pendingSelection.start,
    prefix: pendingSelection.prefix,
    suffix: pendingSelection.suffix
  })
  sortByPosition()
  save()
  hidePopover()
  window.getSelection()?.removeAllRanges()
  paint()
}

function removeHighlight(id) {
  highlights.value = highlights.value.filter((h) => h.id !== id)
  save()
  paint()
}

function clearAll() {
  highlights.value = []
  save()
  paint()
}

// Find where a stored highlight is now: try the quote with its surrounding text
// first, closest to where it was, so short or repeated words land in the right spot.
function locate(text, h) {
  const near = (needle) => {
    let best = -1
    let i = text.indexOf(needle)
    while (i !== -1) {
      if (best === -1 || Math.abs(i - h.start) < Math.abs(best - h.start)) best = i
      i = text.indexOf(needle, i + 1)
    }
    return best
  }
  const pre = h.prefix || ''
  const suf = h.suffix || ''
  let i = near(pre + h.quote + suf)
  if (i !== -1) return i + pre.length
  i = near(pre.slice(-12) + h.quote)
  if (i !== -1) return i + pre.slice(-12).length
  i = near(h.quote + suf.slice(0, 12))
  if (i !== -1) return i
  if (h.quote.trim().length >= 12) return near(h.quote)
  return -1
}

// Ranges (one per text node) covering [from, to) of the index text.
function rangesFor(index, from, to) {
  const out = []
  for (const { node, start } of index.nodes) {
    const end = start + node.data.length
    if (end <= from) continue
    if (start >= to) break
    const r = document.createRange()
    r.setStart(node, Math.max(0, from - start))
    r.setEnd(node, Math.min(node.data.length, to - start))
    out.push(r)
  }
  return out
}

// Recompute every highlight's ranges and hand them to the browser to paint.
function paint() {
  if (!supported.value) return
  const root = enabled.value && contentRoot()
  const byColor = { yellow: [], green: [], pink: [] }
  if (root && highlights.value.length) {
    const index = buildIndex(root)
    for (const h of highlights.value) {
      const at = locate(index.text, h)
      if (at === -1) continue
      ;(byColor[h.color] || byColor.yellow).push(...rangesFor(index, at, at + h.quote.length))
    }
  }
  for (const c of colors) CSS.highlights.set(`sh-${c.id}`, new Highlight(...byColor[c.id]))
}

// Re-paint (debounced) whenever the page content changes, e.g. switching a tab or
// opening an accordion, so highlights follow the text as it appears and disappears.
let observer = null
let paintTimer = null
function schedulePaint() {
  clearTimeout(paintTimer)
  paintTimer = setTimeout(paint, 80)
}
function observe() {
  observer?.disconnect()
  const target = document.querySelector('#VPContent') || document.body
  observer = new MutationObserver(schedulePaint)
  observer.observe(target, { childList: true, subtree: true, characterData: true })
}

function jumpTo(h) {
  const root = contentRoot()
  if (!root) return
  const index = buildIndex(root)
  const at = locate(index.text, h)
  if (at === -1) return
  const [r] = rangesFor(index, at, at + h.quote.length)
  if (!r) return
  const rect = r.getBoundingClientRect()
  window.scrollTo({ top: window.scrollY + rect.top - window.innerHeight / 2, behavior: 'smooth' })
}

// ---------- lifecycle ----------
function init() {
  if (!enabled.value) return
  load()
  // Wait for the markdown content to render before painting.
  nextTick(() => setTimeout(paint, 0))
}

onMounted(() => {
  supported.value = typeof CSS !== 'undefined' && 'highlights' in CSS && typeof Highlight !== 'undefined'
  checkDesktop()
  window.addEventListener('resize', checkDesktop)
  document.addEventListener('mouseup', onMouseUp)
  document.addEventListener('scroll', hidePopover, true)
  observe()
  init()
})

onBeforeUnmount(() => {
  window.removeEventListener('resize', checkDesktop)
  document.removeEventListener('mouseup', onMouseUp)
  document.removeEventListener('scroll', hidePopover, true)
  observer?.disconnect()
  clearTimeout(paintTimer)
  if (supported.value) for (const c of colors) CSS.highlights.delete(`sh-${c.id}`)
})

// Re-initialise on client-side navigation between pages.
watch(() => route.path, () => {
  highlights.value = []
  boardOpen.value = false
  hidePopover()
  paint()
  init()
})

// React to crossing the desktop/mobile threshold (e.g. resizing or rotating).
watch(enabled, (on) => {
  if (on) {
    init()
  } else {
    highlights.value = []
    boardOpen.value = false
    hidePopover()
    paint()
  }
})
</script>

<style scoped>
.study-highlighter {
  font-family: var(--vp-font-family-base);
}

/* ---- color picker popover ---- */
.sh-popover {
  position: fixed;
  z-index: 60;
  display: flex;
  gap: 6px;
  padding: 6px 8px;
  border-radius: 10px;
  background: var(--vp-c-bg-elv);
  border: 1px solid var(--vp-c-divider);
}
.sh-swatch {
  width: 22px;
  height: 22px;
  border-radius: 50%;
  border: 2px solid var(--vp-c-bg-elv);
  cursor: pointer;
  transition: transform 0.15s ease;
}
.sh-swatch:hover { transform: scale(1.15); }
.sh-swatch.is-current { box-shadow: 0 0 0 2px var(--vp-c-text-1); }
.sh-remove {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  margin-left: 4px;
  padding: 0 10px;
  border: 2px solid var(--vp-c-text-1);
  border-radius: 999px;
  background: var(--vp-c-bg);
  color: var(--vp-c-text-1);
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
}
.sh-remove svg { width: 13px; height: 13px; }
.sh-remove:hover { color: var(--vp-c-danger-1, #e11d48); border-color: currentColor; }
.sh-swatch:active { transform: scale(0.92); }

.sh-pop-enter-active,
.sh-pop-leave-active {
  transition: opacity 0.15s ease, transform 0.15s cubic-bezier(0.2, 0, 0, 1);
}
.sh-pop-enter-from,
.sh-pop-leave-to {
  opacity: 0;
  transform: translateY(4px) scale(0.96);
}
.sh-swatch--yellow { background: #ffd84d; }
.sh-swatch--green { background: #7ee08a; }
.sh-swatch--pink { background: #ff8fc4; }

/* ---- floating action button ---- */
.sh-fab {
  position: fixed;
  right: 20px;
  bottom: 20px;
  z-index: 55;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 48px;
  height: 48px;
  border-radius: 50%;
  border: none;
  cursor: pointer;
  color: #fff;
  background: var(--vp-c-brand-1);
  transition: background 0.15s ease;
}
.sh-fab:hover { background: var(--vp-c-brand-2); }
.sh-fab:active { transform: scale(0.94); }
.sh-fab { transition: background 0.15s ease, transform 0.1s ease; }
.sh-fab__icon {
  width: 22px;
  height: 22px;
  animation: sh-icon-in 0.2s cubic-bezier(0.2, 0, 0, 1);
}
@keyframes sh-icon-in {
  from { opacity: 0; transform: rotate(-45deg) scale(0.8); }
  to { opacity: 1; transform: none; }
}
.sh-fab__count {
  position: absolute;
  top: -4px;
  right: -4px;
  min-width: 20px;
  height: 20px;
  padding: 0 5px;
  border-radius: 10px;
  background: var(--vp-c-bg);
  color: var(--vp-c-brand-1);
  border: 1px solid var(--vp-c-brand-1);
  font-size: 11px;
  line-height: 18px;
  box-sizing: border-box;
  text-align: center;
}

/* ---- board panel ---- */
.sh-board {
  position: fixed;
  top: var(--vp-nav-height, 64px);
  right: 0;
  bottom: 0;
  z-index: 54;
  width: 300px;
  max-width: 85vw;
  display: flex;
  flex-direction: column;
  background: var(--vp-c-bg-elv);
  border-left: 1px solid var(--vp-c-divider);
  transform: translateX(100%);
  transition: transform 0.25s cubic-bezier(0.4, 0, 0.2, 1);
}
.sh-board--open { transform: translateX(0); }

.sh-board__head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 14px 16px;
  border-bottom: 1px solid var(--vp-c-divider);
}
.sh-board__heading {
  display: flex;
  align-items: center;
  gap: 8px;
}
.sh-board__title {
  margin: 0;
  font-size: 15px;
  font-weight: 700;
  letter-spacing: -0.01em;
  color: var(--vp-c-text-1);
}
.sh-board__chip {
  min-width: 20px;
  height: 20px;
  padding: 0 6px;
  border-radius: 10px;
  background: var(--vp-c-brand-soft, rgba(59, 130, 246, 0.14));
  color: var(--vp-c-brand-1);
  font-size: 12px;
  font-weight: 600;
  line-height: 20px;
  text-align: center;
}
.sh-board__clear {
  font-size: 12px;
  font-weight: 500;
  color: var(--vp-c-text-3);
  background: none;
  border: none;
  cursor: pointer;
  transition: color 0.15s ease;
}
.sh-board__clear:hover { color: var(--vp-c-danger-1, #e11d48); }

.sh-board__empty {
  padding: 20px 16px;
  margin: 0;
  font-size: 13px;
  line-height: 1.6;
  color: var(--vp-c-text-2);
}

.sh-board__list {
  list-style: none;
  margin: 0;
  padding: 6px 10px 14px;
  overflow-y: auto;
}
.sh-board__item {
  --sh-accent: var(--vp-c-text-3);
  display: flex;
  align-items: center;
  gap: 11px;
  padding: 10px 8px;
  cursor: pointer;
  border-bottom: 1px solid var(--vp-c-divider);
  transition: background 0.15s ease;
}
.sh-board__item:last-child { border-bottom: none; }
.sh-board__item:hover { background: var(--vp-c-bg-soft); }
.sh-board__item--yellow { --sh-accent: #e0a800; }
.sh-board__item--green { --sh-accent: #2f9e44; }
.sh-board__item--pink { --sh-accent: #e64980; }

.sh-board__num {
  flex-shrink: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 26px;
  height: 26px;
  border-radius: 8px;
  font-size: 12px;
  font-weight: 700;
  color: #fff;
  background: var(--sh-accent);
  font-variant-numeric: tabular-nums;
}

.sh-board__text {
  flex: 1;
  font-size: 13px;
  line-height: 1.5;
  color: var(--vp-c-text-2);
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
.sh-board__item:hover .sh-board__text { color: var(--vp-c-text-1); }
.sh-board__del {
  flex-shrink: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 22px;
  height: 22px;
  padding: 0;
  border-radius: 6px;
  background: none;
  border: none;
  cursor: pointer;
  color: var(--vp-c-text-3);
  opacity: 0;
  transition: opacity 0.15s ease, color 0.15s ease, background 0.15s ease;
}
.sh-board__del svg { width: 14px; height: 14px; }
.sh-board__item:hover .sh-board__del { opacity: 1; }
.sh-board__del:hover {
  color: var(--vp-c-danger-1, #e11d48);
  background: var(--vp-c-bg-elv);
}

/* ---- in-page marks (global, see below) ---- */

@media (max-width: 768px) {
  .sh-board { width: 85vw; }
}
</style>

<!-- Painted by the CSS Custom Highlight API, so these are global. -->
<style>
::highlight(sh-yellow) { background-color: #ffe680; color: inherit; }
::highlight(sh-green) { background-color: #aef0b6; color: inherit; }
::highlight(sh-pink) { background-color: #ffb3d9; color: inherit; }
.dark ::highlight(sh-yellow) { background-color: #8a6f12; color: #fff; }
.dark ::highlight(sh-green) { background-color: #2f7d3a; color: #fff; }
.dark ::highlight(sh-pink) { background-color: #a83d75; color: #fff; }
</style>
