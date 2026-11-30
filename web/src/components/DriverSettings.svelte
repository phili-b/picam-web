<script lang="ts">
  // The sensor driver's own menu and on/off controls (e.g. the CDS mode of a sensor), as the driver lists
  // them. Changing one restarts the stream: the sensor must not stream for it. Hidden without any.
  import { api, type DriverSetting } from "../lib/api";
  import { reloadInfo } from "../lib/live.svelte";

  let settings = $state<DriverSetting[]>([]);
  let busy = $state(false);
  let msg = $state(""), error = $state(false);

  async function choose(s: DriverSetting, value: number) {
    busy = true; error = false;
    msg = "Configuring the camera...";
    try {
      settings = await api.setDriverSetting(s.id, value);
      const now = settings.find((x) => x.id === s.id);
      msg = `${s.name}: ${now?.options.find(([v]) => v === now.value)?.[1] ?? now?.value}`;
      await reloadInfo();
    } catch (err) {
      msg = (err as Error).message; error = true;
      settings = await api.driverSettings().catch(() => settings);
    }
    busy = false;
  }

  $effect(() => { api.driverSettings().then((s) => (settings = s)).catch(() => {}); });
</script>

{#each settings as s (s.id)}
  <div class="row">
    <label for="driver-{s.id}">{s.name}</label>
    {#if s.type === "bool"}
      <input id="driver-{s.id}" type="checkbox" checked={s.value !== 0} disabled={busy}
        onchange={(e) => choose(s, (e.target as HTMLInputElement).checked ? 1 : 0)} />
    {:else}
      <select id="driver-{s.id}" value={s.value} disabled={busy}
        onchange={(e) => choose(s, Number((e.target as HTMLSelectElement).value))}>
        {#each s.options as [value, name]}
          <option {value}>{name}</option>
        {/each}
      </select>
    {/if}
  </div>
{/each}
{#if settings.length}
  <div class="msg" class:error data-testid="driver-msg">{msg}</div>
  <p class="note">Settings of the sensor driver. Changing one restarts the stream (the exposure and gain you set
    are kept). The driver keeps them until it is reloaded, e.g. by a reboot.</p>
{/if}
