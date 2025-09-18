<script setup>
import { onMounted, reactive, ref, computed, watch } from 'vue'

const containerRef = ref(null)
const canvasRef = ref(null)
const ctxRef = ref(null)

const baseImage = reactive({ el: null, src: '', w: 0, h: 0 })
const view = reactive({
  w: 800,
  h: 800,
  scale: 1,
  offsetX: 0,
  offsetY: 0,
})

const dpr = Math.max(1, Math.min(window.devicePixelRatio || 1, 2))

let nextId = 1
const overlays = reactive([])
const selectedId = ref(null)
const selected = computed(() => overlays.find(o => o.id === selectedId.value) || null)

const interaction = reactive({
  dragging: false,
  dragType: null,
  startX: 0,
  startY: 0,
  origX: 0,
  origY: 0,
  origOffsetX: 0,
  origOffsetY: 0,
  pinching: false,
  pinchType: null,
  pinchStartDist: 0,
  pinchStartCenterX: 0,
  pinchStartCenterY: 0,
  pinchOrigScale: 1,
  pinchOrigViewScale: 1,
  pinchOrigOffsetX: 0,
  pinchOrigOffsetY: 0,
  pinchImgX: 0,
  pinchImgY: 0,
})
const activePointers = new Map()

const logoOptions = ref([
  {label: "易筋经", url: "https://img.jx3box.com/image/xf/10003.png"},
  {label: "洗髓经", url: "https://img.jx3box.com/image/xf/10002.png"},
  {label: "太虚剑意", url: "https://img.jx3box.com/image/xf/10015.png"},
  {label: "紫霞功", url: "https://img.jx3box.com/image/xf/10014.png"},
  {label: "花间游", url: "https://img.jx3box.com/image/xf/10021.png"},
  {label: "离经易道", url: "https://img.jx3box.com/image/xf/10028.png"},
  {label: "傲血战意", url: "https://img.jx3box.com/image/xf/10026.png"},
  {label: "铁牢律", url: "https://img.jx3box.com/image/xf/10062.png"},
  {label: "冰心诀", url: "https://img.jx3box.com/image/xf/10081.png"},
  {label: "云裳心经", url: "https://img.jx3box.com/image/xf/10080.png"},
  {label: "毒经", url: "https://img.jx3box.com/image/xf/10175.png"},
  {label: "补天诀", url: "https://img.jx3box.com/image/xf/10176.png"},
  {label: "惊羽诀", url: "https://img.jx3box.com/image/xf/10224.png"},
  {label: "天罗诡道", url: "https://img.jx3box.com/image/xf/10225.png"},
  {label: "问水诀", url: "https://img.jx3box.com/image/xf/10144.png"},
  {label: "山居剑意", url: "https://img.jx3box.com/image/xf/10145.png"},
  {label: "笑尘诀", url: "https://img.jx3box.com/image/xf/10268.png"},
  {label: "焚影圣诀", url: "https://img.jx3box.com/image/xf/10242.png"},
  {label: "明尊琉璃体", url: "https://img.jx3box.com/image/xf/10243.png"},
  {label: "铁骨衣", url: "https://img.jx3box.com/image/xf/10389.png"},
  {label: "分山劲", url: "https://img.jx3box.com/image/xf/10390.png"},
  {label: "莫问", url: "https://img.jx3box.com/image/xf/10447.png"},
  {label: "相知", url: "https://img.jx3box.com/image/xf/10448.png"},
  {label: "北傲诀", url: "https://img.jx3box.com/image/xf/10464.png"},
  {label: "凌海诀", url: "https://img.jx3box.com/image/xf/10533.png"},
  {label: "隐龙诀", url: "https://img.jx3box.com/image/xf/10585.png"},
  {label: "太玄经", url: "https://img.jx3box.com/image/xf/10615.png"},
  {label: "灵素", url: "https://img.jx3box.com/image/xf/10626.png"},
  {label: "无方", url: "https://img.jx3box.com/image/xf/10627.png"},
  {label: "孤锋诀", url: "https://img.jx3box.com/image/xf/10698.png"},
  {label: "山海心诀", url: "https://img.jx3box.com/image/xf/10756.png"},
  {label: "周天功", url: "https://img.jx3box.com/image/xf/10786.png"},
  {label: "幽罗引", url: "https://img.jx3box.com/image/xf/10821.png"},
])
const selectedLogoUrl = ref(logoOptions.value[0]?.url || '')

const showGuide = ref(true)

function fitImageToView() {
  if (!baseImage.w || !baseImage.h) return
  const scaleX = view.w / baseImage.w
  const scaleY = view.h / baseImage.h
  view.scale = Math.min(scaleX, scaleY)
  view.offsetX = (view.w - baseImage.w * view.scale) / 2
  view.offsetY = (view.h - baseImage.h * view.scale) / 2
}

function setCanvasSizeToContainer() {
  const el = containerRef.value
  const canvas = canvasRef.value
  if (!el || !canvas) return
  const rect = el.getBoundingClientRect()
  const aspect = view.w / view.h
  let cssW = rect.width
  let cssH = cssW / aspect
  if (cssH > rect.height && rect.height > 0) {
    cssH = rect.height
    cssW = cssH * aspect
  }
  canvas.style.width = cssW + 'px'
  canvas.style.height = cssH + 'px'
  canvas.width = Math.round(cssW * dpr)
  canvas.height = Math.round(cssH * dpr)
  ctxRef.value = canvas.getContext('2d')
  draw()
}

function toCanvasPx(x, y) {
  const canvas = canvasRef.value
  if (!canvas) return { cx: x, cy: y }
  const scaleX = canvas.width / view.w
  const scaleY = canvas.height / view.h
  return { cx: x * scaleX, cy: y * scaleY }
}

function fromCanvasPx(cx, cy) {
  const canvas = canvasRef.value
  if (!canvas) return { x: cx, y: cy }
  const scaleX = canvas.width / view.w
  const scaleY = canvas.height / view.h
  return { x: cx / scaleX, y: cy / scaleY }
}

function addLogo(url) {
  const img = new Image()
  img.crossOrigin = 'anonymous'
  img.onload = () => {
    const minSide = Math.min(view.w, view.h)
    const base = Math.min(img.width, img.height)
    const defaultSize = Math.min(minSide * 0.25, base)
    const scale = defaultSize / base
    const o = {
      id: nextId++,
      type: 'logo',
      x: view.w / 2,
      y: view.h / 2,
      scale,
      rot: 0,
      data: { img, w: img.width, h: img.height }
    }
    overlays.push(o)
    selectedId.value = o.id
    draw()
  }
  img.onerror = () => {
  }
  img.src = url
}

function addText() {
  const o = {
    id: nextId++,
    type: 'text',
    x: view.w / 2,
    y: view.h / 2,
    scale: 1,
    rot: 0,
    data: { text: '双击编辑', font: 'bold 48px/1.2 Noto Sans, system-ui, sans-serif', color: '#ffffff', stroke: '#000000' }
  }
  overlays.push(o)
  selectedId.value = o.id
  draw()
}

function removeSelected() {
  if (!selected.value) return
  const idx = overlays.findIndex(o => o.id === selected.value.id)
  if (idx >= 0) overlays.splice(idx, 1)
  selectedId.value = null
  draw()
}

function bringToFront(id) {
  const idx = overlays.findIndex(o => o.id === id)
  if (idx >= 0) {
    const [o] = overlays.splice(idx, 1)
    overlays.push(o)
  }
}

function draw() {
  const ctx = ctxRef.value
  const canvas = canvasRef.value
  if (!ctx || !canvas) return
  ctx.save()
  ctx.setTransform(1, 0, 0, 1, 0, 0)
  ctx.clearRect(0, 0, canvas.width, canvas.height)
  ctx.restore()

  const scaleX = canvas.width / view.w
  const scaleY = canvas.height / view.h
  ctx.save()
  ctx.scale(scaleX, scaleY)

  ctx.fillStyle = '#111'
  ctx.fillRect(0, 0, view.w, view.h)

  if (baseImage.el) {
    ctx.save()
    ctx.imageSmoothingEnabled = true
    ctx.imageSmoothingQuality = 'high'
    ctx.translate(view.offsetX, view.offsetY)
    ctx.scale(view.scale, view.scale)
    ctx.drawImage(baseImage.el, 0, 0)
    ctx.restore()
  } else if (showGuide.value) {
    ctx.fillStyle = '#333'
    ctx.fillRect(0, 0, view.w, view.h)
    ctx.fillStyle = '#bbb'
    ctx.font = '16px system-ui'
    ctx.textAlign = 'center'
    ctx.fillText('请先上传图片，或直接添加文字/Logo', view.w / 2, view.h / 2)
  }

  overlays.forEach(o => {
    ctx.save()
    ctx.translate(o.x, o.y)
    ctx.rotate(o.rot)
    if (o.type === 'logo') {
      const { img, w, h } = o.data
      const s = o.scale
      const dw = w * s
      const dh = h * s
      ctx.drawImage(img, -dw / 2, -dh / 2, dw, dh)
    } else if (o.type === 'text') {
      const { text, font, color, stroke } = o.data
      ctx.scale(o.scale, o.scale)
      ctx.font = font
      ctx.textAlign = 'center'
      ctx.textBaseline = 'middle'
      if (stroke) {
        ctx.lineWidth = 6
        ctx.strokeStyle = stroke
        ctx.strokeText(text, 0, 0)
      }
      ctx.fillStyle = color
      ctx.fillText(text, 0, 0)
    }
    if (o.id === selectedId.value) {
      ctx.save()
      ctx.strokeStyle = '#4ade80'
      ctx.setLineDash([6, 4])
      ctx.lineWidth = 2
      const bbox = getOverlayBBox(o)
      ctx.strokeRect(bbox.x, bbox.y, bbox.w, bbox.h)
      ctx.restore()
    }
    ctx.restore()
  })

  ctx.restore()
}

function getOverlayBBox(o) {
  if (o.type === 'logo') {
    const { w, h } = o.data
    const s = o.scale
    return { x: - (w * s) / 2, y: - (h * s) / 2, w: w * s, h: h * s }
  } else {
    const fontPx = parseInt(o.data.font.match(/(\d+)px/)?.[1] || '48', 10)
    const text = o.data.text || ''
    const w = Math.max(20, text.length * fontPx * 0.6) * o.scale
    const h = fontPx * 1.2 * o.scale
    return { x: -w/2, y: -h/2, w, h }
  }
}

function hitTestOverlay(px, py) {
  for (let i = overlays.length - 1; i >= 0; i--) {
    const o = overlays[i]
    const dx = px - o.x
    const dy = py - o.y
    const cos = Math.cos(o.rot || 0)
    const sin = Math.sin(o.rot || 0)
    const lx = dx * cos + dy * sin
    const ly = -dx * sin + dy * cos
    const bbox = getOverlayBBox(o)
    if (lx >= bbox.x && lx <= bbox.x + bbox.w && ly >= bbox.y && ly <= bbox.y + bbox.h) {
      return o
    }
  }
  return null
}

function updatePointer(e, add) {
  const rect = canvasRef.value.getBoundingClientRect()
  const cx = (e.clientX - rect.left) * dpr
  const cy = (e.clientY - rect.top) * dpr
  const { x, y } = fromCanvasPx(cx, cy)
  if (add) activePointers.set(e.pointerId, { x, y })
  else activePointers.delete(e.pointerId)
  return { x, y }
}

function getTwoPointers() {
  const it = Array.from(activePointers.values())
  if (it.length < 2) return null
  return [it[0], it[1]]
}

function onPointerDown(e) {
  const { x, y } = updatePointer(e, true)

  const o = hitTestOverlay(x, y)
  if (o) {
    selectedId.value = o.id
    bringToFront(o.id)
    interaction.dragging = true
    interaction.dragType = 'overlay'
    interaction.startX = x
    interaction.startY = y
    interaction.origX = o.x
    interaction.origY = o.y
  } else {
    selectedId.value = null
    interaction.dragging = true
    interaction.dragType = 'pan'
    interaction.startX = x
    interaction.startY = y
    interaction.origOffsetX = view.offsetX
    interaction.origOffsetY = view.offsetY
  }
  const pts = getTwoPointers()
  if (pts) {
    interaction.pinching = true
    interaction.dragging = false
    interaction.dragType = null
    const [p1, p2] = pts
    const dx = p2.x - p1.x
    const dy = p2.y - p1.y
    const dist = Math.hypot(dx, dy)
    const centerX = (p1.x + p2.x) / 2
    const centerY = (p1.y + p2.y) / 2
    interaction.pinchStartDist = dist
    interaction.pinchStartCenterX = centerX
    interaction.pinchStartCenterY = centerY
    const target = selected.value && hitTestOverlay(centerX, centerY) === selected.value ? 'overlay' : 'view'
    interaction.pinchType = target
    if (target === 'overlay' && selected.value) {
      interaction.pinchOrigScale = selected.value.scale
    } else {
      interaction.pinchOrigViewScale = view.scale
      interaction.pinchOrigOffsetX = view.offsetX
      interaction.pinchOrigOffsetY = view.offsetY
      const s = view.scale
      interaction.pinchImgX = (centerX - view.offsetX) / s
      interaction.pinchImgY = (centerY - view.offsetY) / s
    }
  }
  draw()
}

function onPointerMove(e) {
  const { x, y } = updatePointer(e, true)
  if (interaction.pinching) {
    const pts = getTwoPointers()
    if (pts) {
      const [p1, p2] = pts
      const dx = p2.x - p1.x
      const dy = p2.y - p1.y
      const dist = Math.hypot(dx, dy)
      const centerX = (p1.x + p2.x) / 2
      const centerY = (p1.y + p2.y) / 2
      const ratio = Math.max(0.1, Math.min(10, dist / (interaction.pinchStartDist || 1)))
      if (interaction.pinchType === 'overlay' && selected.value) {
        selected.value.scale = Math.max(0.1, Math.min(10, interaction.pinchOrigScale * ratio))
      } else {
        const newScale = Math.min(8, Math.max(0.1, interaction.pinchOrigViewScale * ratio))
        view.scale = newScale
        // Keep image point under fingers' center stable
        const imgX = interaction.pinchImgX
        const imgY = interaction.pinchImgY
        view.offsetX = centerX - imgX * newScale
        view.offsetY = centerY - imgY * newScale
      }
      draw()
      return
    }
  }
  if (!interaction.dragging) return
  const dx = x - interaction.startX
  const dy = y - interaction.startY
  if (interaction.dragType === 'overlay' && selected.value) {
    selected.value.x = interaction.origX + dx
    selected.value.y = interaction.origY + dy
    draw()
  } else if (interaction.dragType === 'pan') {
    view.offsetX = interaction.origOffsetX + dx
    view.offsetY = interaction.origOffsetY + dy
    draw()
  }
}

function onPointerUp(e) {
  updatePointer(e, false)
  interaction.dragging = false
  interaction.dragType = null
  if (interaction.pinching && activePointers.size < 2) {
    interaction.pinching = false
    interaction.pinchType = null
  }
}

function onWheel(e) {
  e.preventDefault()
  const rect = canvasRef.value.getBoundingClientRect()
  const cx = (e.clientX - rect.left) * dpr
  const cy = (e.clientY - rect.top) * dpr
  const { x, y } = fromCanvasPx(cx, cy)
  const prevScale = view.scale
  const delta = -e.deltaY
  const factor = Math.exp(delta * 0.001)
  const newScale = Math.min(8, Math.max(0.1, prevScale * factor))
  const imgX = (x - view.offsetX) / prevScale
  const imgY = (y - view.offsetY) / prevScale
  view.scale = newScale
  view.offsetX = x - imgX * view.scale
  view.offsetY = y - imgY * view.scale
  draw()
}

function handleUpload(ev) {
  const file = ev.target.files && ev.target.files[0]
  if (!file) return
  const url = URL.createObjectURL(file)
  const img = new Image()
  img.onload = () => {
    baseImage.el = img
    baseImage.src = url
    baseImage.w = img.naturalWidth
    baseImage.h = img.naturalHeight
    view.w = baseImage.w
    view.h = baseImage.h
    setCanvasSizeToContainer()
    fitImageToView()
    draw()
  }
  img.src = url
}

function exportImage() {
  const outW = baseImage.w || view.w
  const outH = baseImage.h || view.h
  const out = document.createElement('canvas')
  out.width = outW
  out.height = outH
  const c = out.getContext('2d')
  c.fillStyle = '#111'
  c.fillRect(0, 0, outW, outH)
  if (baseImage.el) {
    const sx = outW / view.w
    const sy = outH / view.h
    c.save()
    c.imageSmoothingEnabled = true
    c.imageSmoothingQuality = 'high'
    c.translate(view.offsetX * sx, view.offsetY * sy)
    c.scale(view.scale * sx, view.scale * sy)
    c.drawImage(baseImage.el, 0, 0)
    c.restore()
  }
  overlays.forEach(o => {
    c.save()
    const sx = outW / view.w
    const sy = outH / view.h
    c.translate(o.x * sx, o.y * sy)
    c.rotate(o.rot)
    if (o.type === 'logo') {
      const { img, w, h } = o.data
      const dw = w * o.scale * sx
      const dh = h * o.scale * sy
      c.drawImage(img, -dw / 2, -dh / 2, dw, dh)
    } else {
      const { text, font, color, stroke } = o.data
      const scaleAvg = (sx + sy) / 2
      c.scale(o.scale * scaleAvg, o.scale * scaleAvg)
      c.font = font
      c.textAlign = 'center'
      c.textBaseline = 'middle'
      if (stroke) {
        c.lineWidth = 6
        c.strokeStyle = stroke
        c.strokeText(text, 0, 0)
      }
      c.fillStyle = color
      c.fillText(text, 0, 0)
    }
    c.restore()
  })
  const url = out.toDataURL('image/png')
  const a = document.createElement('a')
  a.href = url
  a.download = `jx3meme-${new Date().getTime()}.png`
  a.click()
}


function onResize() {
  setCanvasSizeToContainer()
}

onMounted(() => {
  setCanvasSizeToContainer()
  window.addEventListener('resize', onResize)
})

watch([() => view.scale, () => view.offsetX, () => view.offsetY], draw)
watch(overlays, draw, { deep: true })
watch(showGuide, draw)

const selectedRotationDeg = computed({
  get() {
    return selected.value ? (selected.value.rot || 0) * 180 / Math.PI : 0
  },
  set(v) {
    if (selected.value) {
      selected.value.rot = (v || 0) * Math.PI / 180
      draw()
    }
  }
})
</script>

<template>
  <div class="app">
    <header class="toolbar">
      <div class="left">
        <label class="btn">
          上传图片
          <input type="file" accept="image/*" @change="handleUpload" hidden>
        </label>
        <button class="btn" @click="addText">添加文字</button>
        <button class="btn" @click="exportImage" :disabled="!baseImage.el && overlays.length===0">下载图片</button>
        <button class="btn" @click="removeSelected" :disabled="!selected">删除选中</button>
      </div>
      <div class="right">
        <label class="zoom">
          <span style="width: 2em;font-size: 14px;">缩放</span>
          <input type="range" min="0.1" max="8" step="0.01" v-model.number="view.scale">
        </label>
        <label class="cb">
          <input type="checkbox" v-model="showGuide"> 提示
        </label>
      </div>
    </header>

    <main class="workspace">
      <section class="stage" ref="containerRef">
        <canvas ref="canvasRef"
                @pointerdown="onPointerDown"
                @pointermove="onPointerMove"
                @pointerup="onPointerUp"
                @pointerleave="onPointerUp"
                @wheel.prevent="onWheel"></canvas>
      </section>

      <aside class="side">
        <div class="panel" v-if="selected">
          <div class="panel-title">选中元素</div>
          <div v-if="selected.type==='text'" class="field">
            <label>文字</label>
            <input class="input" type="text" v-model="selected.data.text" @input="draw">
          </div>
          <div v-if="selected.type==='text'" class="field">
            <label>颜色</label>
            <input type="color" v-model="selected.data.color" @input="draw">
            <label>描边</label>
            <input type="color" v-model="selected.data.stroke" @input="draw">
          </div>
          <div class="field">
            <label>大小</label>
            <input type="range" min="0.1" max="10" step="0.01" v-model.number="selected.scale" @input="draw">
          </div>
          <div class="field">
            <label>旋转</label>
            <input type="range" min="-180" max="180" step="1" v-model.number="selectedRotationDeg">
            <span style="width:42px;text-align:right;opacity:.7">{{ Math.round(selectedRotationDeg) }}°</span>
          </div>
        </div>

        <div class="panel">
          <div class="panel-title">Logo 选择</div>
          <div class="field">
            <select class="input" v-model="selectedLogoUrl">
              <option v-for="opt in logoOptions" :key="opt.url" :value="opt.url">{{ opt.label }}</option>
            </select>
            <button class="btn" :disabled="!selectedLogoUrl" @click="addLogo(selectedLogoUrl)">添加Logo</button>
          </div>
        </div>
      </aside>
    </main>
  </div>
</template>

<style scoped>
.app { display: flex; flex-direction: column; min-height: 100vh; background: #0b0b0b; color: #eee; }
.toolbar { display: flex; align-items: center; justify-content: space-between; gap: 12px; padding: 10px; border-bottom: 1px solid #222; position: sticky; top: 0; background: rgba(11,11,11,0.9); backdrop-filter: blur(6px); z-index: 5; }
.btn { background: #1f2937; color: #fff; border: 1px solid #374151; padding: 8px 12px; border-radius: 8px; cursor: pointer; font-size: 14px; }
.btn:disabled { opacity: 0.5; cursor: not-allowed; }
.left, .right { display: flex; align-items: center; gap: 8px; flex-wrap: wrap; }
.zoom { display: inline-flex; align-items: center; gap: 8px; }
.cb { display: inline-flex; align-items: center; gap: 6px; font-size: 13px; color: #bbb; }

.workspace { display: grid; grid-template-columns: 1fr 320px; gap: 12px; padding: 12px; flex: 1; min-height: 0; }
.stage { position: relative; display: flex; align-items: center; justify-content: center; background: #111; border: 1px solid #222; border-radius: 10px; min-height: 320px; }
.stage canvas { touch-action: none; border-radius: 10px; }

.side { min-width: 0; }
.panel { background: #0f1220; border: 1px solid #222; border-radius: 10px; padding: 10px; margin-bottom: 12px; }
.panel-title { font-size: 14px; color: #9ca3af; margin-bottom: 8px; }
.field { display: flex; align-items: center; gap: 8px; margin: 8px 0; }
.input { flex: 1; background: #111827; color: #fff; border: 1px solid #374151; border-radius: 6px; padding: 6px 8px; }
.error { color: #fca5a5; font-size: 13px; }

.logo-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; }
.logo-btn { background: #0b0b0b; border: 1px solid #222; border-radius: 8px; padding: 6px; cursor: pointer; }
.logo-btn img { width: 100%; height: 100%; object-fit: contain; display: block; }

@media (max-width: 900px) {
  .workspace { grid-template-columns: 1fr; }
}
</style>
