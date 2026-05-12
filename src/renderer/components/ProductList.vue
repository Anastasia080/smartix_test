<template>
  <div class="product-list">
    <div class="list-header">
      <h2>{{ title }}</h2>
      <div class="product-count-badge" v-if="products.length">
        <span class="count">{{ products.length }}</span> товаров
      </div>
    </div>
    
    <div class="products-grid" v-if="products.length">
      <div 
        v-for="product in products" 
        :key="product.id"
        class="product-card"
        @click="$emit('select-product', product)"
      >
        <div class="product-icon">📦</div>
        <div class="product-info">
          <h3 class="product-name">{{ product.name }}</h3>
          <div class="product-price">{{ formatPrice(product.price) }}</div>
          <div class="product-meta" v-if="product.description">
            {{ truncateText(product.description, 60) }}
          </div>
          <div class="product-details" v-if="product.weight">
            ⚖️ {{ product.weight }} {{ product.unitType || 'кг' }}
          </div>
        </div>
        <div class="product-actions">
          <button class="details-btn">Подробнее</button>
        </div>
      </div>
    </div>
    
    <div class="empty-state" v-else>
      <div class="empty-icon">🔍</div>
      <h3>Товары не найдены</h3>
      <p>Попробуйте изменить параметры поиска или выберите другую категорию</p>
    </div>
  </div>
</template>

<script>
export default {
  name: 'ProductList',
  props: {
    products: Array,
    title: String
  },
  methods: {
    formatPrice(priceInKopecks) {
      const rubles = priceInKopecks / 100;
      return new Intl.NumberFormat('ru-RU', {
        style: 'currency',
        currency: 'RUB',
        minimumFractionDigits: 0,
        maximumFractionDigits: 2
      }).format(rubles);
    },
    
    truncateText(text, maxLength) {
      if (!text) return '';
      if (text.length <= maxLength) return text;
      return text.substring(0, maxLength) + '...';
    }
  }
};
</script>

<style scoped>
.product-list {
  padding: 24px;
  max-width: 1400px;
  margin: 0 auto;
}

.list-header {
  margin-bottom: 24px;
  padding-bottom: 16px;
  border-bottom: 2px solid #e9ecef;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 12px;
}

.list-header h2 {
  margin: 0;
  color: #212529;
  font-size: 24px;
}

.product-count-badge {
  background: #e9ecef;
  padding: 6px 12px;
  border-radius: 20px;
  font-size: 14px;
  color: #495057;
}

.count {
  font-weight: bold;
  color: #667eea;
}

.products-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
  gap: 20px;
}

.product-card {
  background: white;
  border: 1px solid #e9ecef;
  border-radius: 12px;
  padding: 20px;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  gap: 16px;
  position: relative;
}

.product-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 25px rgba(0,0,0,0.1);
  border-color: #667eea;
}

.product-icon {
  font-size: 48px;
  flex-shrink: 0;
}

.product-info {
  flex: 1;
}

.product-name {
  margin: 0 0 8px 0;
  font-size: 16px;
  font-weight: 600;
  color: #212529;
}

.product-price {
  font-size: 20px;
  font-weight: bold;
  color: #667eea;
  margin-bottom: 8px;
}

.product-meta {
  font-size: 13px;
  color: #6c757d;
  line-height: 1.4;
  margin-bottom: 6px;
}

.product-details {
  font-size: 12px;
  color: #adb5bd;
}

.product-actions {
  display: flex;
  align-items: center;
}

.details-btn {
  background: #f8f9fa;
  color: #667eea;
  border: 1px solid #dee2e6;
  padding: 8px 16px;
  border-radius: 8px;
  cursor: pointer;
  font-size: 13px;
  transition: all 0.2s;
}

.details-btn:hover {
  background: #667eea;
  color: white;
  border-color: #667eea;
}

.empty-state {
  text-align: center;
  padding: 80px 20px;
  color: #6c757d;
}

.empty-icon {
  font-size: 64px;
  margin-bottom: 20px;
  opacity: 0.5;
}

.empty-state h3 {
  margin: 0 0 10px 0;
  color: #495057;
}

@media (max-width: 768px) {
  .product-list {
    padding: 16px;
  }
  
  .products-grid {
    grid-template-columns: 1fr;
  }
  
  .product-card {
    flex-direction: column;
    text-align: center;
  }
  
  .product-actions {
    justify-content: center;
  }
}
</style>