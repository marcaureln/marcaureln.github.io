<script setup lang="ts">
const route = useRoute();
const { data: page } = await useAsyncData(route.path, () => queryCollection("superApp").path(route.path).first());
if (!page.value) {
  throw createError({ statusCode: 404, statusMessage: "Page not found", fatal: true });
}

// Google Play must reach this page, so it stays public and only carries a
// noindex tag. A robots.txt Disallow would hide the tag from the crawler and
// leave the URL indexable.
useSeoMeta({
  title: page.value.title,
  description: page.value.description,
  robots: "noindex, nofollow",
});
useHead({ htmlAttrs: { lang: "fr" } });
</script>

<template>
  <article v-if="page">
    <header>
      <h1 class="text-lg font-medium">{{ page.title }}</h1>
      <p v-if="page.updatedAt" class="mt-2 meta-label">
        mise à jour
        <time :datetime="page.updatedAt">{{ formatDate(page.updatedAt) }}</time>
      </p>
    </header>

    <ContentRenderer :value="page" class="prose mt-8 max-w-none" />
  </article>
</template>
