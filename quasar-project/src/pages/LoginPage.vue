<template>
  <q-page padding>
    <h4>Login</h4>
    <q-input filled v-model="username" label="Korisničko ime" />
    <q-input filled type="password" v-model="password" label="Lozinka" />
    <q-btn color="primary" label="Potvrdi" class="q-mt-md" />
  </q-page>
</template>

<script setup>
import { ref } from 'vue'
const username = ref('')
const password = ref('')
</script>
