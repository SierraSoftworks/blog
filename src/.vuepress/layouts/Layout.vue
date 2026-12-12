<template>
  <BaseLayout>
    <!-- Doc pages (the default page type) and plain pages have different slots -->
    <template #doc-after>
      <AboutMe class="layout-about-me" />
    </template>

    <template #page-bottom>
      <AboutMe class="layout-about-me" />
    </template>
  </BaseLayout>
</template>

<script lang="ts">
import { defineComponent } from "vue"
import BaseLayout from "@vuepress/theme-default/layouts/Layout.vue"

export default defineComponent({
  name: "ImprovedLayout",
  components: {
    BaseLayout,
  },
});
</script>

<style>
.layout-about-me {
  margin-top: 3rem;
}
</style>
