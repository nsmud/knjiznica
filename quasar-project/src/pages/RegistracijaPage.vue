<template>
  <q-page padding>
    <h4>Registracija korisnika</h4>
    <q-input filled v-model="ime" label="Ime" />
    <q-input filled v-model="prezime" label="Prezime" />
    <q-input filled v-model="email" label="Email" />
    <q-input filled v-model="korisnickoIme" label="Korisničko ime" />
    <q-input filled type="password" v-model="lozinka" label="Lozinka" />
    <q-btn color="primary" label="Potvrdi" class="q-mt-md" />
  </q-page>
</template>

<script setup>
import { ref } from 'vue'
const ime = ref('')
const prezime = ref('')
const email = ref('')
const korisnickoIme = ref('')
const lozinka = ref('')
</script>
