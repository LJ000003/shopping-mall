<script setup>
import { ref, computed } from 'vue'
import { products } from './data/products.js'

// 购物车：{ [商品id]: 数量 }
const cart = ref({})

// 侧边购物车是否展开
const cartOpen = ref(false)
// 结算成功的提示
const toast = ref('')

// 加入购物车
function addToCart(id) {
  cart.value[id] = (cart.value[id] || 0) + 1
}

function inc(id) {
  cart.value[id]++
}

function dec(id) {
  if (--cart.value[id] <= 0) removeFromCart(id)
}

function removeFromCart(id) {
  delete cart.value[id]
}

// 购物车内商品列表
const cartItems = computed(() =>
  products.filter((p) => cart.value[p.id]).map((p) => ({ ...p, count: cart.value[p.id] }))
)

const totalCount = computed(() =>
  cartItems.value.reduce((sum, item) => sum + item.count, 0)
)

const totalPrice = computed(() =>
  cartItems.value.reduce((sum, item) => sum + item.count * item.price, 0)
)

function checkout() {
  cart.value = {}
  cartOpen.value = false
  toast.value = '🎉 下单成功，感谢购买！'
  setTimeout(() => (toast.value = ''), 2000)
}
</script>

<template>
  <!-- 顶部导航 -->
  <header class="header">
    <h1 class="logo">🛒 小商城</h1>
    <button class="cart-btn" @click="cartOpen = true">
      购物车 <span v-if="totalCount" class="badge">{{ totalCount }}</span>
    </button>
  </header>

  <!-- 商品列表 -->
  <main class="grid">
    <div v-for="p in products" :key="p.id" class="card">
      <div class="thumb">{{ p.emoji }}</div>
      <h3 class="name">{{ p.name }}</h3>
      <div class="row">
        <span class="price">¥{{ p.price }}</span>
        <button class="add-btn" @click="addToCart(p.id)">加入购物车</button>
      </div>
    </div>
  </main>

  <!-- 购物车侧栏 -->
  <div v-if="cartOpen" class="overlay" @click="cartOpen = false"></div>
  <aside :class="['cart', { open: cartOpen }]">
    <div class="cart-head">
      <h2>购物车</h2>
      <button class="close" @click="cartOpen = false">✕</button>
    </div>

    <p v-if="!cartItems.length" class="empty">购物车还是空的～</p>

    <div v-else class="cart-list">
      <div v-for="item in cartItems" :key="item.id" class="cart-item">
        <span class="item-emoji">{{ item.emoji }}</span>
        <div class="item-info">
          <div class="item-name">{{ item.name }}</div>
          <div class="item-price">¥{{ item.price }}</div>
        </div>
        <div class="qty">
          <button @click="dec(item.id)">−</button>
          <span>{{ item.count }}</span>
          <button @click="inc(item.id)">+</button>
        </div>
        <button class="remove" @click="removeFromCart(item.id)">删除</button>
      </div>
    </div>

    <div v-if="cartItems.length" class="cart-foot">
      <div class="total">合计：<b>¥{{ totalPrice }}</b></div>
      <button class="checkout-btn" @click="checkout">去结算</button>
    </div>
  </aside>

  <!-- 结算成功提示 -->
  <Transition name="fade">
    <div v-if="toast" class="toast">{{ toast }}</div>
  </Transition>
</template>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
body {
  font-family: 'PingFang SC', 'Microsoft YaHei', sans-serif;
  background: #f5f6fa;
  color: #333;
}

/* 顶部导航 */
.header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 14px 24px;
  background: #fff;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
  position: sticky;
  top: 0;
  z-index: 10;
}
.logo {
  font-size: 20px;
  color: #ff5000;
}
.cart-btn {
  position: relative;
  border: none;
  background: #ff5000;
  color: #fff;
  padding: 8px 18px;
  border-radius: 20px;
  font-size: 14px;
  cursor: pointer;
}
.badge {
  position: absolute;
  top: -6px;
  right: -6px;
  background: #e53935;
  color: #fff;
  font-size: 12px;
  border-radius: 50%;
  min-width: 18px;
  height: 18px;
  line-height: 18px;
  text-align: center;
  padding: 0 4px;
}

/* 商品网格 */
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
  gap: 20px;
  max-width: 1100px;
  margin: 24px auto;
  padding: 0 24px;
}
.card {
  background: #fff;
  border-radius: 12px;
  padding: 16px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
}
.thumb {
  font-size: 64px;
  text-align: center;
  padding: 20px 0;
  background: #fafafa;
  border-radius: 8px;
}
.name {
  font-size: 15px;
  margin: 12px 0 8px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
.row {
  display: flex;
  align-items: center;
  justify-content: space-between;
}
.price {
  color: #ff5000;
  font-weight: bold;
  font-size: 18px;
}
.add-btn {
  border: 1px solid #ff5000;
  color: #ff5000;
  background: #fff;
  padding: 6px 12px;
  border-radius: 16px;
  font-size: 13px;
  cursor: pointer;
  transition: all 0.2s;
}
.add-btn:hover {
  background: #ff5000;
  color: #fff;
}

/* 购物车侧栏 */
.overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.4);
  z-index: 20;
}
.cart {
  position: fixed;
  top: 0;
  right: -380px;
  width: 360px;
  height: 100vh;
  background: #fff;
  z-index: 30;
  display: flex;
  flex-direction: column;
  transition: right 0.3s ease;
}
.cart.open {
  right: 0;
}
.cart-head {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px;
  border-bottom: 1px solid #eee;
}
.close {
  border: none;
  background: none;
  font-size: 18px;
  cursor: pointer;
}
.cart-list {
  flex: 1;
  overflow-y: auto;
  padding: 12px 16px;
}
.cart-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 10px 0;
  border-bottom: 1px solid #f0f0f0;
}
.item-emoji {
  font-size: 32px;
}
.item-info {
  flex: 1;
}
.item-name {
  font-size: 14px;
}
.item-price {
  color: #ff5000;
  font-size: 14px;
  margin-top: 4px;
}
.qty {
  display: flex;
  align-items: center;
  gap: 8px;
}
.qty button {
  width: 24px;
  height: 24px;
  border: 1px solid #ddd;
  background: #fff;
  border-radius: 4px;
  cursor: pointer;
}
.remove {
  border: none;
  background: none;
  color: #999;
  font-size: 12px;
  cursor: pointer;
}
.remove:hover {
  color: #e53935;
}
.empty {
  text-align: center;
  color: #999;
  margin-top: 60px;
}
.cart-foot {
  padding: 16px;
  border-top: 1px solid #eee;
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.total b {
  color: #ff5000;
  font-size: 20px;
}
.checkout-btn {
  border: none;
  background: #ff5000;
  color: #fff;
  padding: 10px 28px;
  border-radius: 20px;
  font-size: 15px;
  cursor: pointer;
}

/* 提示 */
.toast {
  position: fixed;
  top: 80px;
  left: 50%;
  transform: translateX(-50%);
  background: rgba(0, 0, 0, 0.75);
  color: #fff;
  padding: 12px 24px;
  border-radius: 8px;
  z-index: 40;
}
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
