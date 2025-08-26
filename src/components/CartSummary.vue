<template>
  <div>
    <h2>Cart Summary</h2>
    <p>Total Price: ${{ formattedPrice }}</p>
  </div>
</template>

<script>
export default {
  props: {
    totalPrice: {
      type: Number,
      required: true,
    },
  },
  computed: {
    // Format the total price to two decimal places
    formattedPrice() {
      return this.formatCurrency(this.totalPrice);
    },
  },
  methods: {
    // Format the currency to two decimal places
    formatCurrency(amount) {
      return amount.toFixed(2);
    },
  },
};
</script>

<style scoped>
/* Add styles for Cart Summary */
h2 {
  font-weight: bold;
}
</style>
