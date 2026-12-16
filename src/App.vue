<template>
  <h1 id="title"><img src="/logo.svg" alt="V" />ixen</h1>
  <input id="searchbar" @keyup.enter="search" type="text" placeholder="Search on google" />
  <div v-if="shortcuts.length > 0" id="shortcuts">
    <Link
      v-for="shortcut in shortcuts"
      :key="shortcut.id"
      :url="shortcut.url"
      :name="shortcut.name"
      :img="shortcut.img"
    />
  </div>
  <Modal @close="toggleSettings" v-if="settings">
    <h1>settings</h1>
    <form id="addShortcutForm" @submit.prevent="addShortcut">
      <h2>Add new shortcut</h2>
      <input type="text" name="url" />
      <input type="submit" value="Add" />
    </form>
    <h1>Edir shortcuts</h1>
    <shortcutSetting
      v-for="s in shortcuts"
      :key="s.id"
      :shortcut="s"
      @save="updateShortcut(s.id, $event)"
      @delete="deleteShortcut(s.id)"
    />
  </Modal>
  <button id="settings-button" @click="toggleSettings">
    <i class="material-icons">&#xe8b8;</i>
  </button>
</template>

<script setup>
import { ref, watch } from 'vue'
import Link from './components/Link.vue'
import Modal from './components/Modal.vue'
import ShortcutSetting from './components/shortcutSetting.vue'

const settings = ref(false)
function toggleSettings() {
  settings.value = !settings.value
}

function addShortcut(e) {
  console.log('ljdflsajf')
  const data = new FormData(e.target)

  let url

  try {
    let raw = data.get('url').trim()
    if (!/^https?:\/\//i.test(raw)) raw = 'https://' + raw
    url = new URL(raw)
  } catch {
    return
  }

  shortcuts.value.push({
    id: crypto.randomUUID(),
    url: url.href,
    name: autoName(url.hostname),
    img: favicon(url.hostname),
  })
  localStorage.setItem('shortcuts', JSON.stringify(shortcuts.value))
  toggleSettings()
}

function updateShortcut(id, data) {
  const i = shortcuts.value.findIndex((s) => s.id === id)
  if (i !== -1) {
    shortcuts.value[i] = data
  }
}

function deleteShortcut(id) {
  shortcuts.value = shortcuts.value.filter((s) => s.id != id)
}

function favicon(hostname) {
  return 'https://www.google.com/s2/favicons?sz=64&domain=' + encodeURIComponent(hostname)
}

function autoName(hostname) {
  const parts = hostname.replace(/^www\./, '').split('.')
  if (parts.length > 1) parts.pop() // drop the TLD (com, org, ...)
  return parts
    .reverse()
    .map((p) => p.charAt(0).toUpperCase() + p.slice(1))
    .join(' ')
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
watch(shortcuts, (v) => localStorage.setItem('shortcuts', JSON.stringify(v)), { deep: true })

function search(e) {
  const url = new URL('https://www.google.com/search')
  url.searchParams.set('q', e.target.value)
  window.location.assign(url.href)
}
</script>

<style src="./assets/globalStyle.css"></style>
