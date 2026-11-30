<script lang="ts">
  // The raw view switch under the viewer: the raw frame (grey, before the ISP) instead of the preview,
  // with the display range: black at min, white at max (DN of the sensor's bit depth).
  import { live, rawView, saveRawView } from "../lib/live.svelte";

  const bits = $derived(rawView.bits || live.info?.sensor_modes?.[live.info.mode]?.bit_depth || 10);
  const top = $derived((1 << bits) - 1);

  function setMin(v: number) {
    rawView.min = Math.round(Math.min(Math.max(0, v), top - 1));
    if (rawView.max <= rawView.min) rawView.max = rawView.min + 1;
    saveRawView();
  }
  function setMax(v: number) {
    rawView.max = Math.round(Math.min(Math.max(1, v), top));
    if (rawView.min >= rawView.max) rawView.min = rawView.max - 1;
    saveRawView();
  }
  function auto() {
    if (!rawView.auto) return;
    const [lo, hi] = rawView.auto;
    rawView.min = lo; rawView.max = Math.max(hi, lo + 1);
    saveRawView();
  }
  const num = (e: Event) => Number((e.target as HTMLInputElement).value);
</script>

<div class="bar">
  <label class="inline" title="Show the raw frame (before the ISP) instead of the processed preview">
    <input type="checkbox" bind:checked={rawView.on} onchange={saveRawView} data-testid="raw-view" /> RAW
  </label>
  {#if rawView.on}
    <span class="group">
      <span class="name">min</span>
      <input type="range" min="0" max={top} value={rawView.min} oninput={(e) => setMin(num(e))} aria-label="Display minimum" />
      <input type="number" min="0" max={top} value={rawView.min} onchange={(e) => setMin(num(e))} data-testid="raw-min" />
    </span>
    <span class="group">
      <span class="name">max</span>
      <input type="range" min="0" max={top} value={rawView.max} oninput={(e) => setMax(num(e))} aria-label="Display maximum" />
      <input type="number" min="0" max={top} value={rawView.max} onchange={(e) => setMax(num(e))} data-testid="raw-max" />
    </span>
    <button onclick={auto} disabled={!rawView.auto}
      title="The range of the current frame (0.1 % to 99.9 % of the pixels)">Auto</button>
    <button onclick={() => { setMin(0); setMax(top); }} title="The full range, 0 to {top}">Full</button>
    {#if rawView.error}<span class="error">{rawView.error}</span>{/if}
  {/if}
</div>

<style>
  .bar { display: flex; align-items: center; gap: 8px; margin-top: 6px; min-height: 30px; flex-wrap: wrap; }
  .group { display: flex; align-items: center; gap: 8px; flex: 1 1 220px; min-width: 0; }
  .name { color: var(--grey); font-size: 13px; width: 2.2em; }
  .bar input[type=number] { width: 80px; }
  .bar input[type=range] { min-width: 90px; }
  .error { font-size: 13px; }
</style>
