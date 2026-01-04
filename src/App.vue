<script setup lang="ts">
import { computed, ref } from "vue";
import { marked } from "marked";
import DOMPurify from "dompurify";
import { markdown as mdLang } from "@codemirror/lang-markdown";

import EditorPanel from "./components/EditorPanel.vue";
import PreviewPanel from "./components/PreviewPanel.vue";
import HtmlPanel from "./components/HtmlPanel.vue";

const titleLeft = "Markdown Preview";
const titleRight = "EditorError Test";

const markdownText = ref<string>(`# Welcome

This is a *live* **Markdown** preview app.

- Type in the editor on the left
- See the preview update in real time

\`console.log('code block')\`

> Accessible and responsive.
`);

const errorMsg = ref<string>("");
const savedRemoteId = ref<string | null>(null);
const loadId = ref<string>("");

const renderedHtml = computed(() => {
  try {
    errorMsg.value = "";
    const raw = marked.parse(markdownText.value) as string;
    return DOMPurify.sanitize(raw);
  } catch {
    errorMsg.value = "Render error. Check your Markdown input.";
    return "";
  }
});

const rawHtml = computed(() => {
  try {
    return marked.parse(markdownText.value) as string;
  } catch {
    return "";
  }
});

function downloadMd() {
  const blob = new Blob([markdownText.value], { type: "text/markdown;charset=utf-8" });
  const url = URL.createObjectURL(blob);
  const a = document.createElement("a");
  a.href = url;
  a.download = "markdown.md";
  a.click();
  URL.revokeObjectURL(url);
}

async function onUploadFile(ev: Event) {
  const input = ev.target as HTMLInputElement;
  const file = input.files?.[0];
  if (!file) return;

  markdownText.value = await file.text();
  input.value = "";
}

async function saveToApi() {
  errorMsg.value = "";
  savedRemoteId.value = null;

  try {
    const res = await fetch("https://jsonplaceholder.typicode.com/posts", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ title: "Saved Markdown", body: markdownText.value }),
    });

    if (!res.ok) throw new Error("Save failed");

    const data = (await res.json()) as { id: number };
    savedRemoteId.value = String(data.id); // usually "101"
  } catch (e) {
    errorMsg.value =
      (e as any)?.message ? String((e as any).message) : "Save failed";
  }
}

async function loadFromApi() {
  errorMsg.value = "";
  savedRemoteId.value = null;

  const id = loadId.value.trim();
  if (!id) {
    errorMsg.value = "Enter an ID to load.";
    return;
  }

  try {
    const res = await fetch(
      `https://jsonplaceholder.typicode.com/posts/${encodeURIComponent(id)}`
    );
    if (!res.ok) throw new Error("Could not load that ID.");

    const data = (await res.json()) as { body?: string };
    markdownText.value = data.body ?? "";
    savedRemoteId.value = id;
  } catch (e) {
    errorMsg.value =
      (e as any)?.message ? String((e as any).message) : "Load failed";
  }
}

const cmExtensions = [mdLang()];
</script>

<template>
  <div class="topbar">
    <div class="left">{{ titleLeft }}</div>
    <div class="right">{{ titleRight }}</div>
  </div>

  <main class="grid">
    <EditorPanel v-model="markdownText" :extensions="cmExtensions" />
    <PreviewPanel :html="renderedHtml" />
    <HtmlPanel :html="rawHtml" />
  </main>

  <footer class="controls">
    <button @click="downloadMd">Download .md</button>

    <label class="upload">
      Upload .md
      <input type="file" accept=".md,text/markdown" @change="onUploadFile" />
    </label>

    <button @click="saveToApi">Save to API</button>

    <div class="loadRow">
      <input v-model="loadId" placeholder="Load ID (1–100)" />
      <button @click="loadFromApi">Load</button>
    </div>

    <div class="status">
      <div class="err" v-if="errorMsg">{{ errorMsg }}</div>
      <div v-else>Saved remote ID: <strong>{{ savedRemoteId ?? "—" }}</strong></div>
    </div>
  </footer>
</template>

<style scoped>
.topbar {
  display: flex;
  justify-content: space-between;
  padding: 14px 16px;
  font-size: 18px;
  color: #5b68ff;
}

.grid {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  gap: 18px;
  padding: 0 16px 16px;
}

.controls {
  display: flex;
  gap: 12px;
  align-items: center;
  padding: 12px 16px 18px;
}

button {
  padding: 10px 14px;
  border: 1px solid #ddd;
  background: #f7f7f7;
  border-radius: 10px;
  cursor: pointer;
}

.upload {
  padding: 10px 14px;
  border: 1px solid #ddd;
  background: #f7f7f7;
  border-radius: 10px;
  cursor: pointer;
}
.upload input {
  display: none;
}

.loadRow {
  display: flex;
  gap: 8px;
  align-items: center;
}

.loadRow input {
  padding: 10px 12px;
  border: 1px solid #ddd;
  border-radius: 10px;
  width: 160px;
}

.status {
  margin-left: auto;
  min-width: 260px;
}

.err {
  color: #b00020;
}

@media (max-width: 1100px) {
  .grid {
    grid-template-columns: 1fr;
  }
  .controls {
    flex-wrap: wrap;
  }
}
</style>