<template>
  <BaseLayout>
    <!--
      The theme no longer has a sidebar by default, so the post metadata which
      used to live at the bottom of the sidebar is shown above the content.
    -->
    <template #doc-before>
      <ul class="post-metadata">
        <li class="post-metadata__item">
          Authored
          <DateTime class="post-metadata__date" :time="frontmatter.date" />
        </li>

        <li class="post-metadata__item" v-if="(frontmatter.tags || []).length">
          <span class="tag" v-for="tag in frontmatter.tags || []" :key="tag"
            >#{{ tag }}</span
          >
        </li>
      </ul>
    </template>

    <template #doc-after>
      <AboutMe class="layout-about-me" />
    </template>
  </BaseLayout>
</template>

<script lang="ts">
import { defineComponent } from "vue"
import { usePageFrontmatter } from "vuepress/client"
import BaseLayout from "@vuepress/theme-default/layouts/Layout.vue"

export default defineComponent({
  name: "BlogPost",
  components: {
    BaseLayout,
  },
  setup() {
    const frontmatter = usePageFrontmatter();

    return {
      frontmatter,
    };
  },
});
</script>

<style>
.post-metadata {
  display: flex;
  flex-wrap: wrap;
  align-items: baseline;
  gap: 0.25rem 1rem;
  margin: 0 0 1.5rem;
  padding: 0 0 0.75rem;
  list-style: none;
  border-bottom: 1px solid var(--vp-c-divider);
  color: var(--vp-c-text-2);
  font-size: 0.9rem;
}

.post-metadata__date {
  opacity: 0.8;
}

.post-metadata .tag {
  font-weight: bold;
  margin-right: 0.5rem;
}

.layout-about-me {
  margin-top: 3rem;
}
</style>
