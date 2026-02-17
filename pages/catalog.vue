<template>
  <div class="catalog">
    <div class="catalog__container">
      <h1 class="catalog__title">Каталог</h1>
      
      <div class="catalog__content">
        <div class="products-grid">
          <ProductCard 
            v-for="product in allProducts" 
            :key="product.id" 
            :product="product" 
          />
        </div>
        
        <div class="catalog__loading-section">
          <LoadingSpinner v-if="isLoading" />
          
          <button 
            v-if="showLoadMoreButton" 
            class="catalog__load-more"
            @click="loadMore"
          >
            Показать ещё
          </button>
          
          <ErrorMessage 
            v-if="hasError" 
            @retry="loadMore" 
          />
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue';
import type { Product, ProductsResponse } from '../types';

const products = ref<Product[]>([]);
const currentPage = ref(1);
const isLoading = ref(false);
const hasError = ref(false);
const totalPages = ref(1);

const allProducts = computed(() => products.value);
const showLoadMoreButton = computed(() => 
  !isLoading.value && 
  !hasError.value && 
  currentPage.value < totalPages.value
);

const fetchProducts = async (page: number): Promise<ProductsResponse | null> => {
  try {
    const response = await fetch(`https://test-task-api.tapir.ws/products?page=${page}`);
    if (!response.ok) {
      throw new Error(`Произошла ошибка, попробуйте позже: ${response.status}`);
    }
    return await response.json();
  } catch (error) {
    console.error('Произошла ошибка, попробуйте позже', error);
    return null;
  }
};

const loadMore = async () => {
  if (isLoading.value) return;
  
  isLoading.value = true;
  hasError.value = false;
  
  try {
    const nextPage = currentPage.value + 1;
    const data = await fetchProducts(nextPage);
    
    if (data) {
      products.value.push(...data.products);
      currentPage.value = data.currentPage;
      totalPages.value = data.totalPages;
    } else {
      hasError.value = true;
    }
  } catch (error) {
    hasError.value = true;
  } finally {
    isLoading.value = false;
  }
};

const initialData = await fetchProducts(1);

if (initialData) {
  products.value = initialData.products;
  currentPage.value = initialData.currentPage;
  totalPages.value = initialData.totalPages;
}
</script>

<style lang="scss">
.catalog {
  padding: 40px 0;
  
  &__container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 20px;
  }
  
  &__title {
    font-size: 32px;
    font-weight: 700;
    margin: 0 0 40px 0;
    color: #333;
  }
  
  &__content {
    display: flex;
    flex-direction: column;
    gap: 40px;
  }
  
  &__loading-section {
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100px;
  }
  
  &__load-more {
    background-color: #007bff;
    color: white;
    border: none;
    border-radius: 8px;
    padding: 16px 32px;
    font-size: 16px;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.3s;
    
    &:hover {
      background-color: #0056b3;
      transform: translateY(-2px);
      box-shadow: 0 4px 12px rgba(0, 123, 255, 0.3);
    }
    
    &:active {
      transform: translateY(0);
    }
    
    &:disabled {
      opacity: 0.6;
      cursor: not-allowed;
      transform: none;
    }
  }
}

.products-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 24px;
  
  @media (max-width: 768px) {
    grid-template-columns: repeat(auto-fill, minmax(160px, 1fr));
    gap: 16px;
  }
  
  @media (max-width: 480px) {
    grid-template-columns: repeat(2, 1fr);
    gap: 12px;
  }
}
</style>
