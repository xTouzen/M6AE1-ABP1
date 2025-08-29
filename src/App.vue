<script setup>
// Imports
  import UserList from './components/UserList.vue'
  //Declarar variables
  const saludo = 'Hola Mundo'
  const styleColor = 'color: blue'
  //Arreglos
  const arregloColor = ['red', 'green', 'blue']
  const activo = true
  const frutas = ['Manzana','Pera','Naranja']
  const objetoFruta = [
    {id: 1, nombre: 'Manzana', color: 'red', precio: 100},
    {id: 2, nombre: 'Pera', color: 'green', precio: 200},
    {id: 3, nombre: 'Naranja', color: 'orange', precio: 300},
    {id: 4, nombre: 'Limon', color: 'yellow', precio: 400},
    {id: 5, nombre: 'Uva', color: 'purple', precio: 500},
  ]

  const objetoFruta2 = {
    id: 1, nombre: 'Manzana', color: 'red', precio: 100
  }
</script>

<template>
  <!-- Mostrar variable -->
  <h1>{{ saludo }}</h1>
  <!-- Mostrar css -->
  <h2 :style="styleColor">Estilo dinamico</h2>
  <!-- Mostrar arreglo -->
  <h2> {{ arregloColor[1]}}</h2>
  <h2> {{ activo ? 'Activo' : 'Inactivo'}}</h2>
  <!-- Directivas -->
  <!-- v-if (Siempre juntos)-->
  <h2 v-if="activo">Activo</h2>
  <h2 v-else>Inactivo</h2>
  <!-- v-show (Mostrar/Ocultar)-->
  <h2 v-show="activo">Activo</h2>
  <h2 v-show="!activo">Inactivo</h2>
  <!-- v-for -->
  <ul>
    <li v-for="fruta in frutas" :key="fruta">
      {{ fruta }}
    </li>
  </ul>
  <ul>
    <li v-for="(fruta, index) in frutas" :key="index">
      {{index}} - {{ fruta }}
    </li>
  </ul>
  <!-- v-for con array de objetos -->
  <ul>
    <li v-for="fruta in objetoFruta" :key="fruta.id">
      {{fruta.id}} - {{fruta.nombre}} - {{fruta.color}} - {{fruta.precio}}
    </li>
  </ul>
  <ul>
    <li v-for="(value, index) in objetoFruta2" :key="index">
      {{index}} - {{ value }}
    </li>
  </ul>
  <hr>
  <UserList />
</template>

<style>
  h1 {
    color: red;
  }
</style>