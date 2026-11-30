<script lang="ts">
  // Live preview on a canvas: wheel to zoom around the cursor, drag to pan, double-click to fit,
  // Shift+drag to draw a ROI. Zoomed in far enough, the raw pixels themselves are drawn (from
  // /api/raw/crop, in DN) with a grid and their values. All drawing happens in one
  // requestAnimationFrame loop outside Svelte's rendering, so mouse moves never re-render the page.
  // In the raw view (rawView.on) the raw frame (/api/raw/frame, 4 a second) is drawn instead of the
  // preview, black at rawView.min and white at rawView.max, and the MJPEG stream is not read.
  import { untrack } from "svelte";
  import { api, type RawCrop, type RawFrame } from "../lib/api";
  import { live, rawView } from "../lib/live.svelte";

  const RAW_IMAGE_FROM = 6;     // screen px per raw pixel from which the raw crop is drawn
  const GRID_FROM = 14;         // ... the pixel grid
  const VALUES_FROM = 34;       // ... the pixel values
  const MAX_SCREEN_PER_RAW = 96;
  const ROI_COLOURS = ["#9acd56", "#00adfd", "#ffaa00", "#e254ff", "#ff5a5a", "#ffffff"];

  let container: HTMLDivElement;
  let canvas: HTMLCanvasElement;
  let frame: ImageBitmap | null = null;   // latest preview frame, decoded from the MJPEG stream
  let readout = $state("");
  let zoomText = $state("fit");
  const coarse = window.matchMedia?.("(pointer: coarse)").matches ?? false;   // touch screen

  // View: preview pixel (u, v) is drawn at screen (ox + u * s, oy + v * s)
  let s = 1, ox = 0, oy = 0, fitted = true;
  let crop: RawCrop | null = null;
  let cropCanvas: HTMLCanvasElement | null = null;
  let drag: { x: number; y: number; mode: "pan" | "roi"; rx: number; ry: number } | null = null;
  let roiDraft: { x: number; y: number; w: number; h: number } | null = null;
  let mouse: { x: number; y: number } | null = null;

  // Raw view: the latest raw frame and its grey image for the current min and max
  let raw: RawFrame | null = null;
  let rawCanvas: HTMLCanvasElement | null = null;
  let rawDrawn = { time: -1, min: -1, max: -1 };

  // Without a preview frame yet (raw view since the page opened), view coordinates are raw pixels
  const iw = () => frame?.width || live.info?.raw.size[0] || 1;
  const ih = () => frame?.height || live.info?.raw.size[1] || 1;
  function viewRect(): [number, number, number, number] {
    const v = live.frames?.view;
    if (v) return v;
    const size = live.info?.raw.size ?? [iw(), ih()];
    return [0, 0, size[0], size[1]];
  }
  const rawPerPreview = () => { const v = viewRect(); return (v[2] - v[0]) / iw(); };
  const screenPerRaw = () => s / rawPerPreview();
  function screenToRaw(x: number, y: number): [number, number] {
    const v = viewRect();
    return [v[0] + ((x - ox) / s) * rawPerPreview(), v[1] + ((y - oy) / s) * ((v[3] - v[1]) / ih())];
  }
  function rawToScreen(x: number, y: number): [number, number] {
    const v = viewRect();
    return [ox + ((x - v[0]) / rawPerPreview()) * s, oy + ((y - v[1]) / ((v[3] - v[1]) / ih())) * s];
  }

  function fit() {
    const cw = canvas.width, ch = canvas.height;
    s = Math.min(cw / iw(), ch / ih());
    ox = (cw - iw() * s) / 2;
    oy = (ch - ih() * s) / 2;
    fitted = true;
  }

  function resize() {
    const r = container.getBoundingClientRect();
    const dpr = window.devicePixelRatio || 1;
    const w = Math.max(1, Math.round(r.width * dpr)), h = Math.max(1, Math.round(r.height * dpr));
    // Setting the canvas size clears it: only when it changed, and draw again at once, or the
    // browser can show a black frame
    if (canvas.width !== w || canvas.height !== h) {
      canvas.width = w;
      canvas.height = h;
    }
    if (fitted) fit();
    draw();
  }

  function zoomAt(x: number, y: number, factor: number) {
    const minS = Math.min(canvas.width / iw(), canvas.height / ih());
    const maxS = MAX_SCREEN_PER_RAW * rawPerPreview();
    const ns = Math.min(maxS, Math.max(minS, s * factor));
    ox = x - ((x - ox) / s) * ns;
    oy = y - ((y - oy) / s) * ns;
    s = ns;
    fitted = ns <= minS * 1.0001;
    if (fitted) fit();
  }

  const pos = (e: MouseEvent): [number, number] => {
    const r = canvas.getBoundingClientRect(), dpr = canvas.width / r.width;
    return [(e.clientX - r.left) * dpr, (e.clientY - r.top) * dpr];
  };

  function onWheel(e: WheelEvent) {
    e.preventDefault();
    const [x, y] = pos(e);
    zoomAt(x, y, Math.exp(-e.deltaY * 0.0015));
  }

  // Touch: two fingers pinch to zoom around their midpoint and pan with it
  const touches = new Map<number, [number, number]>();
  let pinch: { d: number; mx: number; my: number } | null = null;
  function pinchState() {
    const [[ax, ay], [bx, by]] = [...touches.values()];
    return { d: Math.hypot(bx - ax, by - ay) || 1, mx: (ax + bx) / 2, my: (ay + by) / 2 };
  }

  function onDown(e: PointerEvent) {
    if (e.button !== 0) return;
    try { canvas.setPointerCapture(e.pointerId); } catch { /* pointer already gone */ }
    const [x, y] = pos(e);
    if (e.pointerType === "touch") {
      touches.set(e.pointerId, [x, y]);
      if (touches.size === 2) { pinch = pinchState(); drag = null; roiDraft = null; return; }
      if (touches.size > 2) return;
    }
    const [rx, ry] = screenToRaw(x, y);
    drag = { x, y, mode: e.shiftKey ? "roi" : "pan", rx, ry };
  }

  function onMove(e: PointerEvent) {
    const [x, y] = pos(e);
    if (e.pointerType === "touch" && touches.has(e.pointerId)) {
      touches.set(e.pointerId, [x, y]);
      if (pinch && touches.size >= 2) {
        const p = pinchState();
        ox += p.mx - pinch.mx; oy += p.my - pinch.my;
        fitted = false;
        zoomAt(p.mx, p.my, p.d / pinch.d);
        pinch = p;
        return;
      }
    }
    mouse = { x, y };
    if (drag?.mode === "pan") {
      ox += x - drag.x; oy += y - drag.y;
      drag.x = x; drag.y = y;
      fitted = false;
    } else if (drag?.mode === "roi") {
      const [rx, ry] = screenToRaw(x, y);
      roiDraft = {
        x: Math.round(Math.min(rx, drag.rx)), y: Math.round(Math.min(ry, drag.ry)),
        w: Math.round(Math.abs(rx - drag.rx)), h: Math.round(Math.abs(ry - drag.ry)),
      };
    }
  }

  async function onUp(e: PointerEvent) {
    if (e.pointerType === "touch") {
      touches.delete(e.pointerId);
      if (pinch) {
        // End of a pinch: the finger left on the screen pans on from where it is
        pinch = null;
        const rest = [...touches.values()][0];
        drag = rest ? { x: rest[0], y: rest[1], mode: "pan", rx: 0, ry: 0 } : null;
        return;
      }
    }
    const draft = roiDraft;
    drag = null;
    roiDraft = null;
    if (draft && draft.w >= 2 && draft.h >= 2) {
      const raw = live.info?.raw.size ?? [Infinity, Infinity];
      const r = { name: `ROI${live.rois.length + 1}`, x: Math.max(0, draft.x), y: Math.max(0, draft.y), w: draft.w, h: draft.h };
      if (r.x < raw[0] && r.y < raw[1]) {
        try { live.rois = await api.setRois([...live.rois, r]); } catch (e) { readout = (e as Error).message; }
      }
    }
  }

  // Raw crop of the visible area, a few times a second while zoomed in
  async function fetchCrop() {
    if (!canvas || !live.info || screenPerRaw() < RAW_IMAGE_FROM) { crop = null; return; }
    const [x0, y0] = screenToRaw(0, 0), [x1, y1] = screenToRaw(canvas.width, canvas.height);
    const [rw, rh] = live.info.raw.size;
    const x = Math.max(0, Math.floor(x0)), y = Math.max(0, Math.floor(y0));
    const w = Math.min(rw, Math.ceil(x1) + 1) - x, h = Math.min(rh, Math.ceil(y1) + 1) - y;
    if (w < 1 || h < 1 || w > 128 || h > 128) { crop = null; return; }
    try {
      const c = await api.rawCrop(x, y, w, h);
      // Grey image of the raw values, drawn without smoothing: in the raw view with its min and max,
      // else with gamma 1/2.2 to look like the preview
      const full = (1 << c.bits) - 1;
      const grey = rawView.on ? rawGrey() : (v: number) => Math.round(255 * Math.pow(Math.min(1, v / full), 1 / 2.2));
      const cc = cropCanvas ?? document.createElement("canvas");
      cc.width = c.w; cc.height = c.h;
      const ctx = cc.getContext("2d")!, data = ctx.createImageData(c.w, c.h);
      c.values.forEach((v, i) => {
        const g = grey(v);
        data.data[4 * i] = data.data[4 * i + 1] = data.data[4 * i + 2] = g;
        data.data[4 * i + 3] = 255;
      });
      ctx.putImageData(data, 0, 0);
      cropCanvas = cc;
      crop = c;
    } catch { crop = null; }
  }

  // DN -> grey 0..255, linear from rawView.min (black) to rawView.max (white)
  function rawGrey() {
    const lo = rawView.min, span = Math.max(1, rawView.max - rawView.min);
    return (v: number) => Math.max(0, Math.min(255, Math.round(((v - lo) * 255) / span)));
  }

  // The 0.1 % and 99.9 % points of a raw frame, from a sample of ~100k pixels (for Auto)
  function percentiles(data: Uint16Array): [number, number] {
    const k = Math.max(1, Math.floor(data.length / 100_000));
    const sample = new Uint16Array(Math.ceil(data.length / k));
    for (let i = 0, j = 0; i < data.length; i += k) sample[j++] = data[i];
    sample.sort();
    const at = (p: number) => sample[Math.min(sample.length - 1, Math.floor(p * sample.length))];
    return [at(0.001), at(0.999)];
  }

  let rawBusy = false;
  async function fetchRaw() {
    if (rawBusy || !rawView.on) return;
    rawBusy = true;
    try {
      const f = await api.rawFrame(raw?.time);
      if (f && rawView.on) {
        const first = !raw;
        raw = f;
        rawView.bits = f.bits;
        rawView.auto = percentiles(f.data);
        if (first && fitted) resize();
      }
      rawView.error = "";
    } catch (e) { rawView.error = (e as Error).message; }
    rawBusy = false;
  }

  // The grey image of the raw frame, through a look-up table of every DN value
  function rebuildRaw() {
    if (!raw) return;
    const r = raw, grey = rawGrey(), lut = new Uint32Array(1 << Math.max(1, r.bits));
    for (let v = 0; v < lut.length; v++) { const g = grey(v); lut[v] = 0xff000000 | (g << 16) | (g << 8) | g; }
    const cc = rawCanvas ?? document.createElement("canvas");
    if (cc.width !== r.width || cc.height !== r.height) { cc.width = r.width; cc.height = r.height; }
    const ctx = cc.getContext("2d")!, img = ctx.createImageData(r.width, r.height);
    const px = new Uint32Array(img.data.buffer), top = lut.length - 1;
    for (let i = 0; i < r.data.length; i++) px[i] = lut[Math.min(top, r.data[i])];
    ctx.putImageData(img, 0, 0);
    rawCanvas = cc;
    rawDrawn = { time: r.time, min: rawView.min, max: rawView.max };
  }

  function draw() {
    const ctx = canvas.getContext("2d")!;
    ctx.setTransform(1, 0, 0, 1, 0, 0);
    ctx.fillStyle = "#000";
    ctx.fillRect(0, 0, canvas.width, canvas.height);
    const spr = screenPerRaw();
    ctx.imageSmoothingEnabled = spr < 3;
    if (rawView.on) {
      if (raw && (raw.time !== rawDrawn.time || rawView.min !== rawDrawn.min || rawView.max !== rawDrawn.max)) rebuildRaw();
      if (raw && rawCanvas) {
        const [sx, sy] = rawToScreen(0, 0);
        ctx.drawImage(rawCanvas, sx, sy, raw.rawWidth * spr, raw.rawHeight * spr);
      }
    } else if (frame) ctx.drawImage(frame, ox, oy, iw() * s, ih() * s);

    if (crop && cropCanvas && spr >= RAW_IMAGE_FROM) {
      const [sx, sy] = rawToScreen(crop.x, crop.y);
      ctx.imageSmoothingEnabled = false;
      ctx.drawImage(cropCanvas, sx, sy, crop.w * spr, crop.h * spr);
      if (spr >= GRID_FROM) {
        ctx.strokeStyle = "rgba(0,0,0,0.35)"; ctx.lineWidth = 1;
        ctx.beginPath();
        for (let i = 0; i <= crop.w; i++) { const x = Math.round(sx + i * spr) + 0.5; ctx.moveTo(x, sy); ctx.lineTo(x, sy + crop.h * spr); }
        for (let j = 0; j <= crop.h; j++) { const y = Math.round(sy + j * spr) + 0.5; ctx.moveTo(sx, y); ctx.lineTo(sx + crop.w * spr, y); }
        ctx.stroke();
      }
      if (spr >= VALUES_FROM) {
        ctx.font = `${Math.min(16, spr / 3.2)}px sans-serif`;
        ctx.textAlign = "center"; ctx.textBaseline = "middle";
        ctx.lineWidth = 3; ctx.strokeStyle = "rgba(0,0,0,0.8)"; ctx.fillStyle = "#fff";
        for (let j = 0; j < crop.h; j++) for (let i = 0; i < crop.w; i++) {
          const cx = sx + (i + 0.5) * spr, cy = sy + (j + 0.5) * spr;
          if (cx < -spr || cy < -spr || cx > canvas.width + spr || cy > canvas.height + spr) continue;
          const t = String(crop.values[j * crop.w + i]);
          ctx.strokeText(t, cx, cy); ctx.fillText(t, cx, cy);
        }
      }
    }

    // ROIs
    ctx.font = "13px sans-serif"; ctx.textAlign = "left"; ctx.textBaseline = "top"; ctx.lineWidth = 2;
    live.rois.forEach((r, i) => {
      const [x0, y0] = rawToScreen(r.x, r.y), [x1, y1] = rawToScreen(r.x + r.w, r.y + r.h);
      const col = ROI_COLOURS[i % ROI_COLOURS.length];
      ctx.strokeStyle = col; ctx.strokeRect(x0, y0, x1 - x0, y1 - y0);
      const label = `${r.name}: ${r.mean == null ? "-" : r.mean.toFixed(1)}`;
      ctx.lineWidth = 3; ctx.strokeStyle = "rgba(0,0,0,0.7)"; ctx.strokeText(label, x0 + 4, y0 + 3);
      ctx.fillStyle = col; ctx.fillText(label, x0 + 4, y0 + 3); ctx.lineWidth = 2;
    });
    if (roiDraft) {
      const [x0, y0] = rawToScreen(roiDraft.x, roiDraft.y), [x1, y1] = rawToScreen(roiDraft.x + roiDraft.w, roiDraft.y + roiDraft.h);
      ctx.setLineDash([6, 4]); ctx.strokeStyle = "#fff"; ctx.strokeRect(x0, y0, x1 - x0, y1 - y0); ctx.setLineDash([]);
    }

    // Readout under the cursor (raw pixel and, when known, its value)
    zoomText = fitted ? "fit" : `${spr.toFixed(spr < 10 ? 2 : 0)} px per raw pixel`;
    if (mouse) {
      const [rx, ry] = screenToRaw(mouse.x, mouse.y).map(Math.floor);
      let value = "";
      if (crop && rx >= crop.x && ry >= crop.y && rx < crop.x + crop.w && ry < crop.y + crop.h) {
        value = ` = ${crop.values[(ry - crop.y) * crop.w + (rx - crop.x)]} DN`;
      } else if (rawView.on && raw && raw.step === 1 && rx >= 0 && ry >= 0 && rx < raw.width && ry < raw.height) {
        value = ` = ${raw.data[ry * raw.width + rx]} DN`;
      }
      readout = roiDraft ? `ROI ${roiDraft.x}, ${roiDraft.y}, ${roiDraft.w}x${roiDraft.h}` : `x ${rx}, y ${ry}${value}`;
    }
  }

  // The MJPEG stream, read with fetch and split into JPEGs by their Content-Length headers. Each
  // JPEG is decoded with createImageBitmap. (An <img> with the stream as source is not used:
  // drawing it on a canvas shows only the first frame in Firefox.)
  const enc = new TextEncoder(), dec = new TextDecoder();
  const HEADER_END = enc.encode("\r\n\r\n");
  function indexOf(buf: Uint8Array, pat: Uint8Array, from = 0) {
    outer: for (let i = from; i <= buf.length - pat.length; i++) {
      for (let j = 0; j < pat.length; j++) if (buf[i + j] !== pat[j]) continue outer;
      return i;
    }
    return -1;
  }
  let decoding = false;
  async function show(jpeg: Uint8Array<ArrayBuffer>) {
    if (decoding) return;            // still decoding the previous frame: drop this one
    decoding = true;
    try {
      const bmp = await createImageBitmap(new Blob([jpeg], { type: "image/jpeg" }));
      const first = !frame || frame.width !== bmp.width || frame.height !== bmp.height;
      frame?.close();
      frame = bmp;
      if (first && fitted) resize();
    } catch { /* a damaged frame: skip it */ }
    decoding = false;
  }
  async function readStream(signal: AbortSignal) {
    while (!signal.aborted) {
      try {
        const res = await fetch("/stream.mjpg", { signal, cache: "no-store" });
        const reader = res.body!.getReader();
        let buf = new Uint8Array(0);
        for (;;) {
          const { done, value } = await reader.read();
          if (done) break;
          const joined = new Uint8Array(buf.length + value.length);
          joined.set(buf); joined.set(value, buf.length);
          buf = joined;
          // complete parts: "--FRAME", Content-Type and Content-Length: n headers, a blank
          // line, n bytes of JPEG, CRLF
          for (;;) {
            const end = indexOf(buf, HEADER_END);
            if (end < 0) break;
            const m = /Content-Length:\s*(\d+)/i.exec(dec.decode(buf.subarray(0, end)));
            const start = end + HEADER_END.length;
            if (!m) { buf = buf.slice(start); continue; }
            const n = Number(m[1]);
            if (buf.length < start + n) break;
            show(buf.slice(start, start + n));
            buf = buf.slice(start + n);
          }
        }
      } catch { /* service restarting, network gone: retry */ }
      if (!signal.aborted) await new Promise((r) => setTimeout(r, 1000));
    }
  }
  // The preview stream, or in the raw view the raw frames
  $effect(() => {
    if (rawView.on) {
      untrack(fetchRaw);
      const id = setInterval(fetchRaw, 250);
      return () => { clearInterval(id); raw = null; rawCanvas = null; rawDrawn = { time: -1, min: -1, max: -1 }; };
    }
    const ctl = new AbortController();
    readStream(ctl.signal);
    return () => ctl.abort();
  });

  // Set up once: untracked, so the live state read while setting up (fetchCrop and draw read
  // live.info and live.frames) does not make Svelte run this again on every poll, which cleared the
  // canvas (a black frame) once a second
  $effect(() => untrack(() => {
    resize();
    const ro = new ResizeObserver(resize);
    ro.observe(container);
    let raf = 0;
    const loop = () => { draw(); raf = requestAnimationFrame(loop); };
    raf = requestAnimationFrame(loop);
    const cropTimer = setInterval(fetchCrop, 250);
    return () => { cancelAnimationFrame(raf); clearInterval(cropTimer); ro.disconnect(); };
  }));
</script>

<div class="viewer" bind:this={container}>
  <canvas
    bind:this={canvas}
    data-testid="viewer"
    onwheel={onWheel}
    onpointerdown={onDown}
    onpointermove={onMove}
    onpointerup={onUp}
    onpointercancel={onUp}
    onpointerleave={() => { mouse = null; readout = ""; }}
    ondblclick={fit}
  ></canvas>
  <div class="hud">
    <span>{zoomText}</span>
    <span data-testid="readout">{readout}</span>
    <span class="hint">{coarse ? "pinch: zoom · drag: pan · double-tap: fit"
      : "wheel: zoom · drag: pan · double-click: fit · Shift+drag: new ROI"}</span>
  </div>
</div>

<style>
  .viewer { position: relative; flex: 1; min-height: 0; min-width: 0; overflow: hidden; background: #000; border-radius: 4px; }
  canvas { position: absolute; inset: 0; width: 100%; height: 100%; cursor: crosshair; touch-action: none; }
  .hud { position: absolute; left: 0; right: 0; bottom: 0; display: flex; gap: 16px; padding: 4px 10px;
    font-size: 12px; color: var(--text); background: rgba(20, 22, 20, 0.7); pointer-events: none; }
  .hint { margin-left: auto; color: var(--grey); }
</style>
