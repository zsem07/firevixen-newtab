<template>
  <h1 id="title"><img src="/logo.svg" alt="V" />ixen</h1>
  <input id="searchbar" @keyup.enter="search" type="text" placeholder="Search on google" />
  <Link
    url="https://www.youtube.com"
    name="youtube"
    img="https://www.youtube.com/s/desktop/a7eea984/img/favicon.ico"
  />
</template>

<script setup>
import Link from './components/Link.vue'
function search(e) {
  const url = new URL('https://www.google.com/search')
  url.searchParams.set('q', e.target.value)
  window.location.assign(url.href)
}
</script>

<style src="./assets/globalStyle.css"></style>
