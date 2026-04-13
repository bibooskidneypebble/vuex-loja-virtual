<template>
  <div>
    <h2>Carrinho</h2>
    <p>Total: {{ cartCount }}</p>
    <button @click="addProduct">Adicionar</button>
  </div>
</template>

<script>
export default {
  computed: {
    cartCount() {
      return this.$store.getters.cartItemCount;
    }
  },
  methods: {
    addProduct() {
      const product = { name: "Produto Teste" };
      this.$store.dispatch('addToCart', product);
    }
  }
}
</script>