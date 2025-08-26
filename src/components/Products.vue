<template>
  <div>
    <ul>
      <!-- Loop through products and display their names and prices -->
      <li
        v-for="product in products"
        :key="product.name"
        :class="{ affordable: product.price < 20, expensive: product.price >= 20 }"
      >
        <span>{{ product.name }} - ${{ product.price }}</span>
        <!-- Conditionally show price based on showPrice property -->
        <span v-if="product.showPrice"> - Price: ${{ product.price }}</span>
      </li>
    </ul>

    <!-- Display the total price of all products -->
    <p>Total Price: ${{ totalCost }}</p>

    <!-- Pass the total price to CartSummary component -->
    <CartSummary :totalPrice="totalCost" />
  </div>
</template>

<script>
import CartSummary from './CartSummary.vue';  // Import CartSummary component

export default {
  components: {
    CartSummary,  // Register CartSummary component
  },
  data() {
    return {
      // Define an array of products with name, price, and showPrice flag
      products: [
        { name: 'Product 1', price: 10, showPrice: true },
        { name: 'Product 2', price: 25, showPrice: false },
        { name: 'Product 3', price: 30, showPrice: true },
      ],
    };
  },
  computed: {
    // Compute the total cost of all products
    totalCost() {
      return this.products.reduce((sum, product) => sum + product.price, 0);
    },
  },
};
</script>

<style scoped>
/* Add classes to style affordable and expensive products */
.affordable {
  color: green;
}

.expensive {
  color: red;
  font-weight: bold;
}
</style>
