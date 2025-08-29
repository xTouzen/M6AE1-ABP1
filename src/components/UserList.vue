<script setup>
    // declarar un objeto
    const empleados = [
        {id: 1, nombre: 'Pedro', apellido: 'Nina', tag: '@Tou'},
        {id: 2, nombre: 'Julian', apellido: 'Castillo', tag: '@Mark'},
        {id: 3, nombre: 'Violeta', apellido: 'Ruiz', tag: '@BlueG'},
    ]
</script>

<template>
    <h1>Lista de usuarios</h1>
    <table class="table">
  <thead>
    <tr>
      <th scope="col">#</th>
      <th scope="col">First</th>
      <th scope="col">Last</th>
      <th scope="col">Handle</th>
    </tr>
  </thead>
  <tbody>
    <tr v-for="usuario in empleados" :key="usuario.id">
      <th scope="row">{{ usuario.id }}</th>
      <td>{{ usuario.nombre }}</td>
      <td>{{ usuario.apellido }}</td>
      <td>{{ usuario.tag }}</td>
    </tr>
  </tbody>
</table>
</template>

<style>

</style>