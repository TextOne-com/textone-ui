<script setup lang="ts">
import {
  type DataColumn,
  type Filters,
  filterRows,
  filterValueOf,
  isFilterActive,
  TxButton,
  TxColumnFilter,
  TxSegmentedControl,
  TxTableOptions,
} from "@textone-com/vue";
import { computed, ref } from "vue";

type Letter = { id: number; subject: string; pages: number };
const letters: Letter[] = [
  { id: 1, subject: "Carta a la librería", pages: 2 },
  { id: 2, subject: "Invitación a la feria", pages: 1 },
  { id: 3, subject: "Carta al colegio", pages: 4 },
];
const columns: DataColumn<Letter>[] = [
  { id: "subject", header: "Asunto", value: (l) => l.subject, filter: "text" },
  { id: "pages", header: "Páginas", value: (l) => l.pages, filter: "range", align: "right" },
];
const filters = ref<Filters>({ subject: { kind: "text", text: "carta" } });
const shown = computed(() => filterRows(letters, columns, filters.value));
const active = computed(() => columns.filter((c) => isFilterActive(filters.value[c.id])).length);
const kind = ref("all");
const kinds = [
  { value: "all", label: "Todas" },
  { value: "sent", label: "Enviadas" },
];
</script>

<template>
  <Story title="TxTableOptions" group="documento">
    <Variant title="Playground">
      <div class="story-pad" style="display: block; max-width: 390px">
        <div style="display: flex; justify-content: space-between; align-items: center">
          <TxSegmentedControl v-model="kind" :options="kinds" label="Cartas" />
          <TxTableOptions :active="active">
            <div v-for="c in columns" :key="c.id">
              <p class="tx-dt__menu-title">{{ c.header }}</p>
              <TxColumnFilter
                :column="c"
                :value="filterValueOf(c, filters)"
                :options="[]"
                @change="(v) => (filters = { ...filters, [c.id]: v })"
              />
            </div>
            <template #actions="{ close }">
              <TxButton variant="default" @click="close()">Exportar</TxButton>
            </template>
          </TxTableOptions>
        </div>
        <ul>
          <li v-for="l in shown" :key="l.id">{{ l.subject }}</li>
        </ul>
      </div>
    </Variant>
  </Story>
</template>

<docs lang="md">
# TxTableOptions

A list's tools **on a phone, behind three dots**: one 40 px button beside the list's own switch or
search, opening a sheet from the bottom with the order, the filters and what the list can do.
TxDataTable uses it for its cards; use it directly for a list that is not a table. On a desk
there is room: keep the tools in sight.

| Prop | Type | Default | |
|---|---|---|---|
| `open` | `boolean` (`v-model:open`) | `false` | |
| `label` | `string` | `Opciones de la lista` | The button's name and the sheet's title |
| `active` | `number` | `0` | Filters that are on: counted on the button and said in its name |

**Slots:** the default (`{ close }`), for the order and the filters; `actions` (`{ close }`), for
buttons at the end.

A column's filter is `TxColumnFilter` (`column`, `value`, `options`, `@change`), with
`filterValueOf(column, filters)` for its value, `isFilterActive(filter)` to count, and
`filterRows(rows, columns, filters)` to apply them. Fields in the sheet are 44 px high with 16 px
text: under that, iOS zooms into the field.
</docs>
