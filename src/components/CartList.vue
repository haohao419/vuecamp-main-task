<template>
  <div class="col-md-4">
    <h2 class="mb-3">購物車</h2>
    <div v-if="cart.length === 0" class="text-center text-muted">
      <p>購物車是空的</p>
    </div>
    <ul v-else class="list-group mb-3">
      <li
        class="list-group-item d-flex justify-content-between align-items-center"
        v-for="item in cart"
        :key="item.id"
      >
        <div>
          <h6 class="my-0">{{ item.name }}</h6>
          <small class="text-muted">數量：{{ item.count }}</small>
        </div>
        <div>
          <span class="text-muted">$ {{ item.price * item.count }}</span>
          <button class="btn btn-sm btn-outline-danger ms-2" @click="deleteCartItem(item)">
            移除
          </button>
        </div>
      </li>
    </ul>
  </div>
</template>

<script setup>
import { inject } from 'vue'
defineProps({
  cart: {
    type: Array,
  },
})

const emit = defineEmits(['delete-cart-item'])
const deleteCartItem = (item) => {
  emit('delete-cart-item', item)
  showNotification(`已將${item.name}從購物車刪除了`)
}

const showNotification = inject('showNotification')
</script>
