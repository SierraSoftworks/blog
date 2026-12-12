<template>
  <BaseLayout>
    <!--
      The theme no longer has a sidebar by default, so the project links which
      used to live at the bottom of the sidebar are shown above the content.
    -->
    <template #doc-before>
      <nav class="project-links" aria-label="Project links">
        <a v-if="frontmatter.download" :href="frontmatter.download as string" class="project-links__link" data-m:click="action=download;project={{ frontmatter.repo }}">
          Download
        </a>

        <a v-if="frontmatter.docs" :href="frontmatter.docs as string" class="project-links__link" data-m:click="action=docs;project={{ frontmatter.repo }}">
          Documentation
        </a>

        <a v-if="frontmatter.repo && frontmatter.releases" :href="releasesUrl" class="project-links__link" data-m:click="action=github/releases;project={{ frontmatter.repo }}">
          View Releases
        </a>

        <a v-if="frontmatter.repo" :href="repoUrl" class="project-links__link" data-m:click="action=github;project={{ frontmatter.repo }}">
          View on GitHub
        </a>

        <a v-if="frontmatter.repo" :href="issuesUrl" class="project-links__link" data-m:click="action=github/issues;project={{ frontmatter.repo }}">
          Report an Issue
        </a>
      </nav>
    </template>
  </BaseLayout>
</template>

<script lang="ts">
import { defineComponent, computed } from "vue";
import { usePageFrontmatter } from "vuepress/client"
import BaseLayout from "@vuepress/theme-default/layouts/Layout.vue"

export default defineComponent({
  name: "GitHubProject",
  components: {
    BaseLayout,
  },
  setup() {
    const frontmatter = usePageFrontmatter()
    const repoUrl = computed(() => `https://github.com/${frontmatter.value.repo}`)
    const releasesUrl = computed(() => `https://github.com/${frontmatter.value.repo}/releases`)
    const issuesUrl = computed(() => `https://github.com/${frontmatter.value.repo}/issues/new`)

    return {
      frontmatter,
      repoUrl,
      releasesUrl,
      issuesUrl
    }
  }
});
</script>

<style>
.project-links {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin: 0 0 1.5rem;
}

.project-links__link {
  display: inline-block;
  padding: 0.25rem 0.9rem;
  border: 1px solid var(--vp-c-brand);
  border-radius: 20px;
  color: var(--vp-c-brand);
  font-size: 0.9rem;
  font-weight: 500;
  text-decoration: none;
  transition: background-color 0.25s, color 0.25s;
}

.project-links__link:hover {
  background-color: var(--vp-c-brand-bg);
  border-color: var(--vp-c-brand-bg);
  color: var(--vp-c-white);
}
</style>
