<script setup lang="ts">
defineProps<{
  html: string;
  height?: string;
}>();
</script>

<template>
  <section class="panel">
    <h2 class="panel-title">
      <span class="muted">Syntax highlighted</span> Preview
    </h2>

    <div class="box" :style="{ height: height ?? '62vh' }" v-html="html"></div>
  </section>
</template>