<script setup lang="ts">
defineProps<{
  html: string;
  height?: string;
}>();
</script>

<template>
  <section class="panel">
    <h2 class="panel-title">Rendered HTML</h2>

    <pre class="box pre" :style="{ height: height ?? '62vh' }">{{ html }}</pre>
  </section>
</template>