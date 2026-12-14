<template>
  <a :href="url" class="quicklink">
    <img :src="img" />
    <span>{{ name }}</span>
  </a>
</template>

<script setup>
const props = defineProps(['url', 'img', 'name'])
</script>
