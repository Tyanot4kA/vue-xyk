<script setup>
    import { onMounted, onUnmounted } from 'vue'

    onMounted(() => {
    console.log('Alert component mounted')
    })

    onUnmounted(() => {
    console.log('Alert component unmounted')
    })
</script>

<template>
  <div class="alert">
    <div class="alert-icon">
      <slot name="icon"></slot>
    </div>
    <div class="alert-content">
      <slot></slot>
    </div>
    <div class="alert-actions">
      <slot name="actions"></slot>
    </div>
  </div>
</template>

<style scoped>
    .alert {
    display: flex;
    align-items: center;
    padding: 1rem;
    border: 1px solid #ccc;
    border-radius: 4px;
    background-color: #f9f9f9;
    }

    .alert-icon {
    margin-right: 0.5rem;
    }

    .alert-content {
    flex: 1;
    }

    .alert-actions {
    margin-left: 0.5rem;
    }
</style>