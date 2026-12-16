<template>
  <form class="shortcut-form" @submit.prevent="save">
    <img :src="draft.img" alt="" />
    <input class="name" v-model="draft.name" placeholder="Name" required />
    <input class="url" v-model="draft.url" type="url" placeholder="https://example.com" required />
    <input class="icon" v-model="draft.img" placeholder="Icon URL" />
    <button type="submit">Save</button>
    <button type="button" class="danger" @click="emit('delete')">Delete</button>
  </form>
</template>

<script setup>
import { reactive, watch } from 'vue'

const props = defineProps({
  shortcut: { type: Object, required: true },
})
const emit = defineEmits(['save', 'delete'])

// local copy, so edits don't touch the real data until Save
const draft = reactive({ ...props.shortcut })

// if the parent's data changes (e.g. after a delete shifts the list), resync
watch(
  () => props.shortcut,
  (s) => Object.assign(draft, s),
)

function save() {
  emit('save', { ...draft })
}
</script>

<style scoped>
.shortcut-form {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.5rem;
  border: 1px solid transparent;
  border-radius: 12px;
}
.shortcut-form:focus-within {
  border-color: var(--primary-title-color);
}
.shortcut-form img {
  width: 32px;
  height: 32px;
  flex-shrink: 0;
  object-fit: contain;
  border-radius: 8px;
}
.shortcut-form input {
  min-width: 0; /* lets inputs shrink instead of overflowing */
}
.name {
  flex: 1 1 120px;
}
.url {
  flex: 2 1 180px;
}
.icon {
  flex: 2 1 180px;
}
</style>
