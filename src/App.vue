<template>
  <h1 id="title"><img src="/logo.svg" alt="V" />ixen</h1>
  <input id="searchbar" @keyup.enter="search" type="text" placeholder="Search on google" />
  <div v-if="shortcuts.length > 0" id="shortcuts">
    <Link
      v-for="(shortcut, index) in shortcuts"
      :key="index"
      :url="shortcut.url"
      :name="shortcut.name"
      :img="shortcut.img"
    />
  </div>
  <Modal @close="toggleSettings" v-if="settings">
    <h1>settings</h1>
  </Modal>
  <button id="settings-button" @click="toggleSettings">
    <i class="material-icons">&#xe8b8;</i>
  </button>
</template>

<script setup>
import { ref } from 'vue'
import Link from './components/Link.vue'
import Modal from './components/Modal.vue'

const settings = ref(false)
function toggleSettings() {
  settings.value = !settings.value
}

function loadShortcuts() {
  try {
    const parsed = JSON.parse(localStorage.getItem('shortcuts'))
    return Array.isArray(parsed) ? parsed : []
  } catch {
    return []
  }
}

const shortcuts = ref(loadShortcuts())

function search(e) {
  const url = new URL('https://www.google.com/search')
  url.searchParams.set('q', e.target.value)
  window.location.assign(url.href)
}
</script>

<style src="./assets/globalStyle.css"></style>
