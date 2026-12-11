<script lang="ts">
  import { vehicleStore } from '#stores/vehicle.svelte';
  import { withBase } from '#lib/utils';
  import Fuel from '@lucide/svelte/icons/fuel';
  import Wrench from '@lucide/svelte/icons/wrench';
  import Bell from '@lucide/svelte/icons/bell';

  const vehicles = $derived(vehicleStore.vehicles ?? []);
  const label = (v: { make?: string | null; model?: string | null }) =>
    `${v.make ?? ''} ${v.model ?? ''}`.trim();
</script>

<svelte:head>
  <meta name="viewport" content="width=device-width, initial-scale=1" />
</svelte:head>

<div class="mx-auto flex max-w-md flex-col gap-5 p-4">
  <header class="pt-2">
    <h1 class="text-2xl font-semibold">Le mie auto</h1>
    <p class="text-muted-foreground text-sm">Scegli cosa vuoi fare</p>
  </header>

  {#if vehicles.length === 0}
    <p class="text-muted-foreground text-center">Nessun veicolo ancora.</p>
  {/if}

  {#each vehicles as v (v.id)}
    <section class="bg-card border-border flex flex-col gap-3 rounded-3xl border p-4">
      <div class="flex items-center gap-3">
        {#if v.image}
          <img
            src={withBase(`/api/files/${v.image}`)}
            alt={label(v)}
            class="size-16 shrink-0 rounded-xl object-cover"
          />
        {/if}
        <h2 class="text-lg font-semibold">
          {label(v)}
          {#if v.licensePlate}
            <span class="text-muted-foreground block text-sm font-normal">{v.licensePlate}</span>
          {/if}
        </h2>
      </div>

      <a
        href={withBase(`/fuel?vehicle=${v.id}&add=1`)}
        class="flex items-center gap-4 rounded-2xl bg-primary p-5 text-primary-foreground"
      >
        <Fuel class="size-8" />
        <span class="text-xl font-semibold">Rifornimento</span>
      </a>

      <div class="grid grid-cols-2 gap-3">
        <a
          href={withBase(`/maintenance?vehicle=${v.id}`)}
          class="bg-muted flex flex-col items-center gap-2 rounded-2xl p-4"
        >
          <Wrench class="size-6" />
          <span class="font-medium">Manutenzione</span>
        </a>
        <a
          href={withBase(`/reminders?vehicle=${v.id}`)}
          class="bg-muted flex flex-col items-center gap-2 rounded-2xl p-4"
        >
          <Bell class="size-6" />
          <span class="font-medium">Promemoria</span>
        </a>
      </div>
    </section>
  {/each}

  <a href={withBase('/dashboard')} class="text-muted-foreground py-4 text-center text-sm underline">
    Dashboard completa
  </a>
</div>
