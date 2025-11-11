<script setup lang="ts">
import { useRoute } from 'vue-router'

const route = useRoute()
</script>
<template>
  <div class="single-project-view">
    <h1>Single Project View {{ route.params?.id }}</h1>
    <!-- Add your project details and components here -->
  </div>
</template>
