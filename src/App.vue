<template>
  <h1 id="title"><img src="/logo.svg" alt="V" />ixen</h1>
  <input id="searchbar" @keyup.enter="search" type="text" placeholder="Search on google" />
</template>

<script>
export default {
  methods: {
    search(e) {
      const url = new URL('https://www.google.com/search')
      url.searchParams.set('q', e.target.value)
      window.location.assign(url.href)
    },
  },
}
</script>

<style src="./assets/globalStyle.css"></style>
