<template>
  <main class="error-page">
    <AtomLogo :size="120" color="#14b8a6" :duration="5000" />
    <p class="error-page__code">{{ error.statusCode }}</p>
    <h1 class="error-page__title">{{ title }}</h1>
    <p class="error-page__text">{{ text }}</p>
    <a :href="homePath" class="error-page__link" @click.prevent="goHome">
      {{ t("error.back") }}
    </a>
  </main>
</template>

<script setup lang="ts">
import type { NuxtError } from "#app";

const props = defineProps<{ error: NuxtError }>();

const { t, locale } = useI18n();
const { init: initTheme } = useTheme();

const isNotFound = computed(() => props.error.statusCode === 404);
const title = computed(() =>
  isNotFound.value ? t("error.notFoundTitle") : t("error.genericTitle"),
);
const text = computed(() =>
  isNotFound.value ? t("error.notFoundText") : t("error.genericText"),
);
const homePath = computed(() => (locale.value === "en" ? "/en" : "/"));

const goHome = () => clearError({ redirect: homePath.value });

useHead(() => ({
  title: `${title.value} — Killian Challeau`,
  htmlAttrs: { lang: locale.value },
  meta: [{ name: "robots", content: "noindex" }],
}));

onMounted(initTheme);
</script>

<style scoped>
.error-page {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 0.75rem;
  padding: 2rem;
  text-align: center;
  background: #0f172a;
  color: #f1f5f9;
}
.error-page__code {
  margin-top: 1.5rem;
  font-size: 14px;
  font-weight: 700;
  letter-spacing: 0.2em;
  color: #14b8a6;
}
.error-page__title {
  font-size: 2rem;
  font-weight: 800;
}
.error-page__text {
  color: #94a3b8;
}
.error-page__link {
  margin-top: 1rem;
  padding: 10px 20px;
  border-radius: 10px;
  font-weight: 600;
  color: #0f172a;
  background: #14b8a6;
}
.error-page__link:hover {
  background: #2dd4bf;
}
:global(html.light-mode .error-page) {
  background: #f8fafc;
  color: #0f172a;
}
:global(html.light-mode .error-page__text) {
  color: #475569;
}
</style>
