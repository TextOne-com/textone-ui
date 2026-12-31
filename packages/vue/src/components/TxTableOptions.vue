<script setup lang="ts">
import { computed } from "vue";
import TxSheet from "./TxSheet.vue";

/**
 * A list's tools on a phone, behind three dots: one button beside the list's own switch, opening
 * a sheet from the bottom with its order, its filters and, in `actions`, what it can do (export).
 * `active` is how many filters are on: the button counts them and says so in its name.
 *
 * TxDataTable uses it for its cards; a list that is not a table uses it on its own. What a finger
 * types or presses inside is 44 px high, and 16 px, or iOS zooms into the field.
 */
const props = withDefaults(defineProps<{ label?: string; active?: number }>(), {
  label: "Opciones de la lista",
  active: 0,
});
const open = defineModel<boolean>("open", { default: false });

const name = computed(() => {
  if (!props.active) return props.label;
  return `${props.label}, ${props.active} ${props.active === 1 ? "filtro activo" : "filtros activos"}`;
});
const close = () => {
  open.value = false;
};
</script>

<template>
  <button
    type="button"
    class="tx-options"
    aria-haspopup="dialog"
    :aria-expanded="open"
    :aria-label="name"
    :data-active="active > 0 || undefined"
    @click="open = true"
  >
    <svg viewBox="0 0 24 24" aria-hidden="true">
      <circle cx="5" cy="12" r="1.9" /><circle cx="12" cy="12" r="1.9" /><circle cx="19" cy="12" r="1.9" />
    </svg>
    <span v-if="active" class="tx-options__count" aria-hidden="true">{{ active }}</span>
  </button>
  <TxSheet v-model:open="open" :title="label">
    <div class="tx-options__body">
      <slot :close="close" />
      <div v-if="$slots.actions" class="tx-options__actions"><slot name="actions" :close="close" /></div>
    </div>
  </TxSheet>
</template>
