<script setup lang="ts" generic="Row">
import { computed } from "vue";
import TxButton from "../components/TxButton.vue";
import TxSegmentedControl from "../components/TxSegmentedControl.vue";
import type { DataColumn, TableLayout } from "../utils/dataTable";

/** Which columns show, which are fixed and how tall the rows are: in a popover, or in the sheet. */
const props = defineProps<{ columns: DataColumn<Row>[]; layout: TableLayout }>();
const emit = defineEmits<{ toggleHidden: [id: string]; togglePin: [id: string]; reset: [] }>();

const densityOptions = [
  { value: "compact", label: "Compacta" },
  { value: "comfortable", label: "Cómoda" },
];
const density = computed({
  get: () => props.layout.density,
  set: (v: string) => {
    props.layout.density = v as TableLayout["density"];
  },
});
</script>

<template>
  <div class="tx-dt__menu">
    <p class="tx-dt__menu-title">Columnas</p>
    <div v-for="c in columns" :key="c.id" class="tx-dt__col-row">
      <label class="tx-dt__check">
        <input
          type="checkbox"
          :checked="!layout.hidden.includes(c.id)"
          :disabled="c.hideable === false"
          @change="emit('toggleHidden', c.id)"
        />
        <span>{{ c.header }}</span>
      </label>
      <button
        v-if="!c.stickyEnd"
        type="button"
        class="tx-dt__pin"
        :aria-pressed="layout.pinned.includes(c.id)"
        :aria-label="layout.pinned.includes(c.id) ? `Soltar ${c.header}` : `Fijar ${c.header}`"
        :title="layout.pinned.includes(c.id) ? 'Soltar' : 'Fijar a la izquierda'"
        @click="emit('togglePin', c.id)"
      >
        <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M15 4.5l-4 4-4 1.5-1.5 1.5 7 7 1.5-1.5 1.5-4 4-4M9 15l-4.5 4.5M14.5 4l5.5 5.5" /></svg>
      </button>
    </div>
    <div class="tx-dt__menu-row">
      <span class="tx-dt__menu-label">Densidad</span>
      <TxSegmentedControl v-model="density" :options="densityOptions" size="xs" label="Densidad" />
    </div>
    <TxButton variant="subtle" size="xs" @click="emit('reset')">Restablecer columnas</TxButton>
  </div>
</template>
