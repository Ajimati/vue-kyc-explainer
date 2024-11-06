<script setup>
import FaceSeekWidget from "./components/FaceSeekWidget.vue";
const ref = import.meta.env.VITE_FACESEEK_REF || "YOURCODE";
</script>

<template>
  <main class="page">
    <h1>How identity verification works</h1>
    <p>A neutral explainer with demos of photo checks.</p>
    <FaceSeekWidget kind="ai" :ref-code="ref" />
    <p><small>Real verification involves documents and liveness, not just a photo search.</small></p>
  </main>
</template>

<style>
.page { max-width: 720px; margin: 2rem auto; padding: 0 1rem; font: 16px/1.6 system-ui, sans-serif; }
</style>
