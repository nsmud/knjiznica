<template>
  <q-page padding>
    <h4>Popis svih knjiga</h4>
    <q-table
      :rows="rows"
      :columns="columns"
      row-key="id"
      flat
      bordered
      separator="horizontal"
    />
  </q-page>
</template>

<script setup>
const columns = [
  { name: 'id', label: 'ID', field: 'id', align: 'left', sortable: true, style: { fontSize: '14px' }, headerStyle: { fontSize: '18px' } },
  { name: 'naslov', label: 'Naslov', field: 'naslov', sortable: true },
  { name: 'autor', label: 'Autor', field: 'autor', sortable: true },
  { name: 'opis', label: 'Opis', field: 'opis' },
  { name: 'slika', label: 'Slika', field: 'slika' },
  { name: 'status', label: 'Status', field: 'status' }
]

const rows = [
  { id: 1, naslov: 'Na Drini ćuprija', autor: 'Ivo Andrić', opis: 'Roman o mostu i ljudima oko njega.', slika: '📘', status: 'Slobodna' },
  { id: 2, naslov: 'Zločin i kazna', autor: 'F. M. Dostojevski', opis: 'Klasik ruske književnosti.', slika: '📗', status: 'Zauzeta' },
  { id: 3, naslov: 'Harry Potter', autor: 'J. K. Rowling', opis: 'Fantastični svijet magije.', slika: '📙', status: 'Slobodna' }
]
</script>