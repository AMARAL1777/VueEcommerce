<script lang="ts">
import { defineComponent } from "vue"

interface Category {
  id: number
  title: string
}

interface Product {
  id: number
  name: string
  price: number
  category: Category
}

interface CartItem {
  product: Product
  quantity: number
}

export default defineComponent({
  data() {
    return {
      products: [
        { id: 1, name: "Mesa", price: 250, category: { id: 1, title: "Móveis" } },
        { id: 2, name: "Estante", price: 500, category: { id: 1, title: "Móveis" } },
        { id: 3, name: "Mouse", price: 80, category: { id: 2, title: "Eletrônicos" } }
      ] as Product[],

      cartItems: [] as CartItem[]
    }
  },

  methods: {
    addToCart(product: Product) {
      const item = this.cartItems.find(i => i.product.id === product.id)

      if (item) {
        item.quantity++
      } else {
        this.cartItems.push({
          product,
          quantity: 1
        })
      }
    }
  },

  computed: {
    totalItems(): number {
      let total = 0

      this.cartItems.forEach(item => {
        total += item.quantity
      })

      return total
    },

    finalPrice(): number {
      let total = 0

      this.cartItems.forEach(item => {
        total += item.product.price * item.quantity
      })

      return total
    }
  }
})
</script>

<template>
  <div style="max-width:600px;margin:auto">
    <h1>E-commerce Vue</h1>

    <h2>Produtos</h2>

    <div v-for="product in products" :key="product.id" style="border:1px solid #ccc;padding:10px;margin-bottom:10px">
      <h3>{{ product.name }}</h3>
      <p>Preço: R$ {{ product.price }}</p>
      <p>Categoria: {{ product.category.title }}</p>

      <button @click="addToCart(product)">
        Adicionar
      </button>
    </div>

    <h2>Carrinho</h2>

    <p>Total de itens: {{ totalItems }}</p>
    <p>Preço final: R$ {{ finalPrice }}</p>
  </div>
</template>