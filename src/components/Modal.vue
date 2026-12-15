<template>
  <div @click.self="$emit('close')" class="modal-backdrop">
    <div class="modal">
      <slot></slot>
    </div>
  </div>
</template>

<script setup></script>
