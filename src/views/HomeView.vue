<script setup>
import Alert from '../components/Alert.vue'

const confirm = () => console.log('Подтверждено')
const cancel = () => console.log('Отменено')
</script>

<template>
  <div>
    <h1>Alert</h1>
    <Alert>
      <template #icon>
        <span>типо иконка</span>
      </template>

      default 

      <template #actions>
        <button @click="confirm">OK</button>
        <button @click="cancel">Отмена</button>
      </template>
    </Alert>
  </div>
</template>
