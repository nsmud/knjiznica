<template>
  <q-page padding>
    <h4>Pretraživanje knjiga</h4>
    <div class="q-pa-md q-gutter-md">
      <q-input v-model="pojam" label="Unesi pojam za pretragu" />
      <q-checkbox v-model="poAutor" label="Pretraži po autoru" />
      <q-checkbox v-model="poNaslov" label="Pretraži po naslovu" />
      <q-btn color="primary" label="Traži" @click="pretrazi" />
    </div>

    <q-table
      v-if="rezultati.length"
      :rows="rezultati"
      :columns="columns"
      row-key="id"
    />
  </q-page>
</template>

<script setup>
import { ref } from 'vue'

const pojam = ref('')
const poAutor = ref(false)
const poNaslov = ref(false)
const rezultati = ref([])

const columns = [
  { name: 'id', label: 'ID', field: 'id' },
  { name: 'naslov', label: 'Naslov', field: 'naslov' },
  { name: 'autor', label: 'Autor', field: 'autor' },
  { name: 'status', label: 'Status', field: 'status' }
]

const sveKnjige = [
  { id: 1, naslov: 'Harry Potter', autor: 'J. K. Rowling', status: 'Slobodna' },
  { id: 2, naslov: 'Na Drini ćuprija', autor: 'Ivo Andrić', status: 'Zauzeta' }
]

function pretrazi() {
  if (!pojam.value) {
    rezultati.value = []
    return
  }
  rezultati.value = sveKnjige.filter(k =>
    (poAutor.value && k.autor.toLowerCase().includes(pojam.value.toLowerCase())) ||
    (poNaslov.value && k.naslov.toLowerCase().includes(pojam.value.toLowerCase()))
  )
}
</script>