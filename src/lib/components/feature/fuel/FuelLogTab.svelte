<script lang="ts">
  import FuelLogForm from './FuelLogForm.svelte';
  import FuelLogImportForm from './FuelLogImportForm.svelte';
  import FuelLogList from './FuelLogList.svelte';
  import Button from '#ui/button/button.svelte';
  import { sheetStore } from '#stores/sheet.svelte';
  import { fuel_import_title, fuel_add_title } from '#lib/paraglide/messages';
</script>

<div class="flex justify-end">
  <Button
    variant="outline"
    size="sm"
    onclick={() =>
      sheetStore.openSheet(FuelLogForm, 'Registra rifornimento passato', '', { past: true })}
  >
    Registra rifornimento passato
  </Button>
</div>

<FuelLogList
  addAction={() => sheetStore.openSheet(FuelLogForm, fuel_add_title(), '')}
  importAction={() => sheetStore.openSheet(FuelLogImportForm, fuel_import_title(), '')}
/>
