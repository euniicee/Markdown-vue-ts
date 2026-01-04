<script setup lang="ts">
import { Codemirror } from "vue-codemirror";
import type { Extension } from "@codemirror/state";

const model = defineModel<string>({ required: true });

defineProps<{
  extensions: Extension[];
  height?: string;
}>();
</script>

<template>
  <section class="panel">
    <h2 class="panel-title">Editor</h2>

    <Codemirror
      v-model="model"
      :extensions="extensions"
      :style="{ height: height ?? '62vh' }"
    />
  </section>
</template>