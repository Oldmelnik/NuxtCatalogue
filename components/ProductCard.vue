<template>
  <a href="#" class="product-card">
    <div class="product-card__image-container">
      <img 
        :src="product.image" 
        :alt="product.name" 
        class="product-card__image"
        loading="lazy"
      />
      <button 
        class="product-card__favorite"
        @click.prevent
        aria-label="Добавить в избранное"
      >
        <span class="heart-icon">♥</span>
      </button>
    </div>
    
    <div class="product-card__content">
      <h3 class="product-card__title">{{ product.name }}</h3>
      
      <div class="product-card__prices">
        <div class="product-card__price">
          {{ formatPrice(product.price) }} ₽
        </div>
        <div class="product-card__price product-card__price--double">
          {{ formatPrice(doublePrice) }} ₽
        </div>
      </div>
    </div>
  </a>
</template>

<script setup lang="ts">
import { computed } from 'vue';
import type { Product } from '../types';

interface Props {
  product: Product;
}

const props = defineProps<Props>();

const doublePrice = computed(() => Math.ceil(props.product.price / 2));

const formatPrice = (price: number): string => {
  return price.toLocaleString('ru-RU');
};
</script>

<style lang="scss">
.product-card {
  display: block;
  text-decoration: none;
  color: inherit;
  transition: transform 0.3s, box-shadow 0.3s;
  
  &:hover {
    transform: translateY(-4px);
    box-shadow: 0 8px 24px rgba(0, 0, 0, 0.1);
  }
  
  &__image-container {
    position: relative;
    width: 100%;
      padding-bottom: 100%;
      overflow: hidden;
      background-color: #f8f9fa;
      border-radius: 8px;
  }
  
  &__image {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: transform 0.3s;
  }
  
  &:hover &__image {
    transform: scale(1.05);
  }
  
  &__favorite {
    position: absolute;
    top: 12px;
    right: 12px;
    background: white;
    border: none;
    border-radius: 50%;
    width: 36px;
    height: 36px;
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    transition: all 0.3s;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
    
    &:hover {
      background-color: #ff4757;
      transform: scale(1.1);
    }
    
    .heart-icon {
      font-size: 18px;
      color: #333;
      transition: color 0.3s;
    }
    
    &:hover .heart-icon {
      color: white;
    }
  }
  
  &__content {
    padding: 16px 0;
  }
  
  &__title {
    font-size: 14px;
    font-weight: 500;
    line-height: 1.4;
    margin: 0 0 12px 0;
    color: #333;
    display: -webkit-box;
    -webkit-line-clamp: 2;
    -webkit-box-orient: vertical;
    overflow: hidden;
  }
  
  &__prices {
    display: flex;
    align-items: center;
    gap: 8px;
  }
  
  &__price {
    font-size: 16px;
    font-weight: 600;
    color: #333;
    
    &--double {
      font-size: 14px;
      color: #999;
      text-decoration: line-through;
    }
  }
}
</style>
