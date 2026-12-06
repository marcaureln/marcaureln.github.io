<script setup lang="ts">
const { data: pages } = await useAsyncData("super-privacy", () =>
  Promise.all([
    queryCollection("superApp").path("/super/privacy").first(),
    queryCollection("superApp").path("/super/privacy-en").first(),
  ]),
);
const [fr, en] = pages.value ?? [];
if (!fr || !en) {
  throw createError({ statusCode: 404, statusMessage: "Page not found", fatal: true });
}

const versions = [
  { lang: "fr", page: fr, updatedLabel: "mise à jour", shownWhenChecked: "group-has-[#lang-en:checked]:hidden" },
  { lang: "en", page: en, updatedLabel: "updated", shownWhenChecked: "hidden group-has-[#lang-en:checked]:block" },
];

// Google Play must reach this page, so it stays public and only carries a
// noindex tag. A robots.txt Disallow would hide the tag from the crawler and
// leave the URL indexable.
useSeoMeta({
  title: fr.title,
  description: fr.description,
  robots: "noindex, nofollow",
});
useHead({ htmlAttrs: { lang: "fr" } });
</script>

<template>
  <article class="group">
    <header class="flex items-baseline justify-between gap-4">
      <h1 class="text-lg font-medium">
        <span v-for="version in versions" :key="version.lang" :lang="version.lang" :class="version.shownWhenChecked">
          {{ version.page.title }}
        </span>
      </h1>
      <fieldset class="flex gap-3 meta-label">
        <legend class="sr-only">Langue / Language</legend>
        <label
          v-for="version in versions"
          :key="version.lang"
          class="cursor-pointer hover:text-fg has-checked:text-fg has-focus-visible:underline"
        >
          <input
            :id="`lang-${version.lang}`"
            type="radio"
            name="lang"
            :value="version.lang"
            :checked="version.lang === 'fr'"
            class="sr-only"
          />
          {{ version.lang }}
        </label>
      </fieldset>
    </header>

    <div v-for="version in versions" :key="version.lang" :lang="version.lang" :class="version.shownWhenChecked">
      <p v-if="version.page.updatedAt" class="mt-2 meta-label">
        {{ version.updatedLabel }}
        <time :datetime="version.page.updatedAt">{{ formatDate(version.page.updatedAt) }}</time>
      </p>
      <ContentRenderer :value="version.page" class="prose mt-8 max-w-none" />
    </div>
  </article>
</template>
