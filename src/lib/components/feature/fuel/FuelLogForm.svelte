<script lang="ts">
  import { onMount } from 'svelte';
  import { goto } from '$app/navigation';
  import { withBase } from '#lib/utils';
  import * as Form from '#ui/form/index.js';
  import Button from '#ui/button/button.svelte';
  import FormLabel from '#appui/FormLabel.svelte';
  import Input from '#appui/input.svelte';
  import { formatDate, parseDate, roundNumber } from '#lib/helper/format.helper';
  import { saveFuelLogWithAttachment } from '#lib/services/fuel.service';
  import { fuelLogStore } from '#stores/fuel-log.svelte';
  import { createSheetForm } from '#lib/composables/sheet-form.svelte';
  import { fuelFormSchema } from '#lib/domain/fuel';
  import configs from '#stores/config.svelte';
  import Banknote from '@lucide/svelte/icons/banknote';
  import Calendar1 from '@lucide/svelte/icons/calendar-1';
  import CircleGauge from '@lucide/svelte/icons/circle-gauge';
  import Fuel from '@lucide/svelte/icons/fuel';
  import SubmitButton from '#appui/SubmitButton.svelte';
  import { toast } from 'svelte-sonner';
  import { sheetStore } from '#stores/sheet.svelte';
  import { vehicleStore } from '#stores/vehicle.svelte';
  import { page } from '$app/state';
  import { readVehicleScope } from '#lib/scope/vehicle-scope.svelte';
  import VehicleSelectField from '#feature/shared/VehicleSelectField.svelte';
  import {
    fuel_toast_saved,
    fuel_toast_updated,
    fuel_toast_error_prefix
  } from '#lib/paraglide/messages';

  // data: undefined = nuovo rifornimento, { past: true } = rifornimento passato, oppure un record da modificare
  let { data } = $props();

  const isPast = $derived(!!data?.past);

  const sf = createSheetForm({
    schema: fuelFormSchema(configs.dateFormat),
    validationMethod: 'onsubmit',
    onUpdated: async ({ form: f }) => {
      if (!f.valid) {
        const msgs = Object.entries(f.errors ?? {}).map(
          ([k, v]) => `${k}: ${Array.isArray(v) ? v.join(', ') : v}`
        );
        toast.error(msgs.join(' · ') || 'Controlla i campi del modulo');
        return;
      }
      if (!f.data.odometer) {
        toast.error('Inserisci il contachilometri');
        return;
      }
      sf.processing = true;
      saveFuelLogWithAttachment(
        { ...f.data, date: parseDate(f.data.date), missedLast: false, notes: null },
        sf.attachment,
        sf.removeExistingAttachment
      ).then((res) => {
        if (res.status == 'OK') {
          toast.success(data?.id ? fuel_toast_updated() : fuel_toast_saved());
          sf.attachment = undefined;
          const fromMobile = page.url.searchParams.get('add') === '1' && !data?.id;
          sheetStore.closeSheet(() => fuelLogStore.reloadFuelLogs());
          if (fromMobile) goto(withBase('/mobile'));
        } else {
          toast.error(`${fuel_toast_error_prefix()}${res.error}`);
        }
        sf.processing = false;
      });
    }
  });

  const { form, enhance } = sf;
  const formData: any = sf.formData;

  const scope = $derived(readVehicleScope(page.url, vehicleStore.vehicles));
  const suppliedVehicleId = $derived(data?.vehicleId || (scope.isFleet ? '' : scope.vehicleId));

  // Prezzo unitario = importo / litri, calcolato automaticamente
  function recalcRate() {
    formData.update((fd: any) => {
      const litres = Number(fd.fuelAmount);
      const amount = Number(fd.cost);
      const rate =
        litres > 0 && amount > 0 ? Math.round((amount / litres) * 1000) / 1000 : null;
      return { ...fd, rate };
    });
  }

  function toggleFull() {
    formData.update((fd: any) => ({ ...fd, filled: !fd.filled }));
  }

  // Campi numerici in ordine: importo, litri, contachilometri
  const FIELD_IDS = ['fuel-cost', 'fuel-litres', 'fuel-odometer'];
  function focusField(index: number) {
    document.getElementById(FIELD_IDS[index])?.focus();
  }
  function onFormKeydown(e: KeyboardEvent) {
    if (e.key !== 'Enter') return;
    const idx = FIELD_IDS.indexOf((e.target as HTMLElement)?.id);
    if (idx === -1 || idx === FIELD_IDS.length - 1) return;
    e.preventDefault();
    focusField(idx + 1);
  }

  onMount(() => {
    if (isPast || data?.id) return;
    setTimeout(() => focusField(0), 350);
  });

  $effect(() => {
    sf.resetAttachment();
    if (data?.id) {
      formData.set({
        ...data,
        date: formatDate(data.date),
        fuelAmount: data.fuelAmount != null ? roundNumber(data.fuelAmount) : null,
        rate: data.rate != null ? Number(Number(data.rate).toFixed(3)) : null,
        cost: data.cost != null ? roundNumber(data.cost) : null,
        odometer: data.odometer,
        attachment: null
      });
    } else {
      formData.set({
        id: null,
        vehicleId: suppliedVehicleId || '',
        date: formatDate(new Date()),
        odometer: null,
        filled: false,
        missedLast: false,
        fuelAmount: null,
        rate: null,
        cost: null,
        notes: null,
        attachment: null
      });
    }
    if (suppliedVehicleId) sf.setVehicleId(suppliedVehicleId);
  });
</script>

<form id="fuel-log-form" use:enhance onsubmit={(e) => e.preventDefault()} onkeydown={onFormKeydown}>
  <fieldset class="flex flex-col gap-4" disabled={sf.processing}>
    {#if !suppliedVehicleId}
      <VehicleSelectField {form} {formData} vehicles={vehicleStore.vehicles ?? []} />
    {/if}

    <Form.Field {form} name="cost" class="w-full">
      <Form.Control>
        {#snippet children({ props })}
          <FormLabel description="Quanto hai pagato">Importo erogato (€)</FormLabel>
          <Input
            {...props}
            id="fuel-cost"
            bind:value={$formData.cost}
            icon={Banknote}
            type="number"
            inputmode="decimal"
            enterkeyhint="next"
            step=".01"
            oninput={recalcRate}
          />
        {/snippet}
      </Form.Control>
      <Form.FieldErrors />
    </Form.Field>

    <Form.Field {form} name="fuelAmount" class="w-full">
      <Form.Control>
        {#snippet children({ props })}
          <FormLabel description="Quanti litri hai messo">Litri</FormLabel>
          <Input
            {...props}
            id="fuel-litres"
            bind:value={$formData.fuelAmount}
            icon={Fuel}
            type="number"
            inputmode="decimal"
            enterkeyhint="next"
            step=".001"
            oninput={recalcRate}
          />
        {/snippet}
      </Form.Control>
      <Form.FieldErrors />
    </Form.Field>

    <Form.Field {form} name="odometer" class="w-full">
      <Form.Control>
        {#snippet children({ props })}
          <FormLabel description="Obbligatorio">Contachilometri</FormLabel>
          <Input
            {...props}
            id="fuel-odometer"
            bind:value={$formData.odometer}
            icon={CircleGauge}
            type="number"
            inputmode="decimal"
            enterkeyhint="done"
            step=".01"
          />
        {/snippet}
      </Form.Control>
      <Form.FieldErrors />
    </Form.Field>

    <div class="flex flex-col gap-2">
      <span class="text-sm font-medium">Prezzo unitario (calcolato)</span>
      <Input
        value={$formData.rate ?? ''}
        icon={Banknote}
        type="number"
        disabled
        placeholder="Inserisci importo e litri"
      />
    </div>

    <div class="flex flex-col gap-2">
      <span class="text-sm font-medium">Pieno?</span>
      <Button
        type="button"
        variant={$formData.filled ? 'default' : 'outline'}
        onclick={toggleFull}
      >
        {$formData.filled ? 'Pieno ✓' : 'Seleziona se hai fatto il pieno'}
      </Button>
    </div>

    <div class:hidden={!isPast}>
      <Form.Field {form} name="date" class="w-full">
        <Form.Control>
          {#snippet children({ props })}
            <FormLabel description="Data del rifornimento">Data</FormLabel>
            <Input {...props} bind:value={$formData.date} icon={Calendar1} type="calendar" />
          {/snippet}
        </Form.Control>
        <Form.FieldErrors />
      </Form.Field>
    </div>

    <SubmitButton processing={sf.processing} class="w-full">Salva</SubmitButton>
  </fieldset>
</form>
