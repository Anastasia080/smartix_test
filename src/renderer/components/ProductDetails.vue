<template>
  <div class="product-details">
    <div class="details-header">
      <h3>📋 Детали товара</h3>
      <button class="close-btn" @click="$emit('close')">✕</button>
    </div>
    
    <div class="details-content">
      <div class="product-main-icon">📦</div>
      
      <div class="detail-section">
        <div class="detail-row">
          <label>Название:</label>
          <span class="value">{{ product.name }}</span>
        </div>
        
        <div class="detail-row highlight">
          <label>Цена:</label>
          <span class="value price">{{ formatPrice(product.price) }}</span>
        </div>
        
        <div class="detail-row" v-if="product.description">
          <label>Описание:</label>
          <span class="value">{{ product.description }}</span>
        </div>
        
        <div class="detail-row" v-if="product.weight">
          <label>Вес/Объем:</label>
          <span class="value">{{ product.weight }} {{ product.unitType || 'кг' }}</span>
        </div>
        
        <div class="detail-row" v-if="product.manufacturer">
          <label>Производитель:</label>
          <span class="value">{{ product.manufacturer }}</span>
        </div>
      </div>
    </div>
    
    <div class="details-footer">
      <button class="buy-btn">
        Добавить в корзину
      </button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'ProductDetails',
  props: {
    product: Object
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
    }
  }
};
</script>

<style scoped>
.product-details {
  height: 100%;
  display: flex;
  flex-direction: column;
}

.details-header {
  padding: 16px 20px;
  background: white;
  border-bottom: 1px solid #e9ecef;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.details-header h3 {
  margin: 0;
  color: #212529;
  font-size: 18px;
}

.close-btn {
  background: none;
  border: none;
  font-size: 20px;
  cursor: pointer;
  color: #adb5bd;
  width: 32px;
  height: 32px;
  border-radius: 50%;
  transition: all 0.2s;
}

.close-btn:hover {
  background: #f8f9fa;
  color: #dc3545;
}

.details-content {
  flex: 1;
  padding: 20px;
  overflow-y: auto;
}

.product-main-icon {
  font-size: 80px;
  text-align: center;
  margin-bottom: 24px;
}

.detail-section {
  background: white;
  border-radius: 12px;
  padding: 16px;
}

.detail-row {
  display: flex;
  padding: 12px 0;
  border-bottom: 1px solid #f0f0f0;
}

.detail-row:last-child {
  border-bottom: none;
}

.detail-row label {
  width: 100px;
  font-weight: 600;
  color: #6c757d;
  font-size: 13px;
  flex-shrink: 0;
}

.detail-row .value {
  flex: 1;
  color: #212529;
  font-size: 14px;
  line-height: 1.5;
}

.detail-row.highlight {
  background: linear-gradient(135deg, #667eea10 0%, #764ba210 100%);
  margin: 0 -16px;
  padding: 12px 16px;
  border-radius: 8px;
}

.detail-row.highlight .value.price {
  font-size: 20px;
  font-weight: bold;
  color: #667eea;
}

.details-footer {
  padding: 20px;
  background: white;
  border-top: 1px solid #e9ecef;
}

.buy-btn {
  width: 100%;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  padding: 14px;
  border-radius: 10px;
  cursor: pointer;
  font-size: 16px;
  font-weight: 600;
  transition: transform 0.2s, box-shadow 0.2s;
}

.buy-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(102, 126, 234, 0.4);
}
</style>