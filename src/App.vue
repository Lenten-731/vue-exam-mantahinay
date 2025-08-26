<script setup>
import Products from './components/Products.vue'
import CartSummary from '../components/CartSummary.vue';

const itemCount = 3
</script>

<template>
  <div id="app">
    <h1>Vue Exam - Mantahinay</h1>
    <Products />
    <CartSummary :itemCount="itemCount" />
  </div>
</template>

<style>
#app { padding: 16px; font-family: system-ui, sans-serif; }
</style>