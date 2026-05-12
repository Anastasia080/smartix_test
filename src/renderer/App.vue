<template>
  <div id="app">
    <header class="app-header">
      <div class="header-content">
        <h1>Каталог товаров</h1>
        <SearchBar @search="handleSearch" />
      </div>
    </header>
    
    <div class="app-container">
      <!-- Боковое меню с категориями -->
      <aside class="sidebar">
        <div class="sidebar-header">
          <h3> Категории</h3>
        </div>
        <CatalogTree 
          :groups="groups" 
          :items="items"
          :selectedGroupId="selectedGroupId"
          @select-group="handleSelectGroup"
        />
      </aside>
      
      <!-- Основной контент -->
      <main class="main-content">
        <template v-if="searchQuery">
          <ProductList 
            :products="searchResults"
            title="🔍 Результаты поиска"
            @select-product="handleSelectProduct"
          />
        </template>
        
        <template v-else-if="selectedGroupId">
          <div v-if="hasChildGroups" class="categories-view">
            <div class="list-header">
              <h2>{{ currentGroupName }}</h2>
              <div class="subtitle">Выберите подкатегорию</div>
            </div>
            <div class="subcategories-grid">
              <div 
                v-for="childGroup in childGroups" 
                :key="childGroup.id"
                class="subcategory-card"
                @click="handleSelectGroup(childGroup.id)"
              >
                <div class="subcategory-icon">{{ getGroupIcon(childGroup) }}</div>
                <h3 class="subcategory-name">{{ childGroup.name }}</h3>
                <div class="subcategory-count">
                  {{ getProductCountInGroup(childGroup.id) }} товаров
                </div>
              </div>
            </div>
          </div>
          
          <div v-else>
            <ProductList 
              :products="currentProducts"
              :title="currentGroupName"
              @select-product="handleSelectProduct"
            />
          </div>
        </template>
        
        <template v-else>
          <ProductList 
            :products="allProducts"
            title="Все товары"
            @select-product="handleSelectProduct"
          />
        </template>
      </main>
      
      <!-- Панель с детальной информацией -->
      <aside class="details-panel" v-if="selectedProduct">
        <ProductDetails 
          :product="selectedProduct"
          @close="selectedProduct = null"
        />
      </aside>
    </div>
  </div>
</template>

<script>
import CatalogTree from './components/CatalogTree.vue';
import ProductList from './components/ProductList.vue';
import ProductDetails from './components/ProductDetails.vue';
import SearchBar from './components/SearchBar.vue';

export default {
  name: 'App',
  components: {
    CatalogTree,
    ProductList,
    ProductDetails,
    SearchBar
  },
  data() {
    return {
      groups: [],
      items: [],
      allProducts: [],
      selectedGroupId: null,
      searchQuery: '',
      selectedProduct: null
    };
  },
  computed: {
    // Корневые группы
    rootGroups() {
      return this.groups.filter(group => group.idParent === null);
    },
    
    // Дочерние группы выбранной категории
    childGroups() {
      if (!this.selectedGroupId) return [];
      return this.groups.filter(group => group.idParent === this.selectedGroupId);
    },
    
    // Есть ли дочерние группы у выбранной категории
    hasChildGroups() {
      return this.childGroups.length > 0;
    },
    
    // Имя текущей группы
    currentGroupName() {
      const group = this.groups.find(g => g.id === this.selectedGroupId);
      return group ? group.name : 'Категория';
    },
    
    // Товары текущей группы
    currentProducts() {
      if (!this.selectedGroupId || this.hasChildGroups) return [];
      return this.allProducts.filter(product => product.groupId === this.selectedGroupId);
    },
    
    // Результаты поиска
    searchResults() {
      if (!this.searchQuery) return [];
      return this.allProducts.filter(product => 
        product.name.toLowerCase().includes(this.searchQuery.toLowerCase()) ||
        (product.description && product.description.toLowerCase().includes(this.searchQuery.toLowerCase()))
      );
    }
  },
  mounted() {
    this.loadCatalog();
  },
  methods: {
    async loadCatalog() {
      try {
        let catalogData;

        if (window.require) {
          const fs = window.require('fs');
          const path = window.require('path');
          
          let catalogPath;
          if (process.env.NODE_ENV === 'development') {
            catalogPath = path.join(process.cwd(), 'data', 'catalog.json');
          } else {
            catalogPath = path.join(process.resourcesPath, 'data', 'catalog.json');
          }
          
          const fileContent = fs.readFileSync(catalogPath, 'utf8');
          catalogData = JSON.parse(fileContent);
        } else {
          const response = await fetch('/data/catalog.json');
          catalogData = await response.json();
        }
        
        this.groups = catalogData.groups;
        this.processItems(catalogData.items);
      } catch (error) {
        console.error('Ошибка загрузки каталога:', error);
      }
    },
    
    processItems(items) {
      this.items = items;
      this.allProducts = items.map(item => ({
        id: item.id,
        name: item.product.name,
        price: item.product.price,
        description: item.product.description,
        weight: item.product.weight,
        unitType: item.product.unitType,
        groupId: item.idGroup
      }));
    },
    
    // Количество товаров в группе
    getProductCountInGroup(groupId) {
      return this.allProducts.filter(product => product.groupId === groupId).length;
    },
    
    // Общее количество товаров в группе (включая все подгруппы)
    getTotalProductsInGroup(groupId) {
      let total = this.getProductCountInGroup(groupId);
      
      const childGroups = this.groups.filter(g => g.idParent === groupId);
      for (const childGroup of childGroups) {
        total += this.getTotalProductsInGroup(childGroup.id);
      }
      
      return total;
    },
    
    // Иконка для группы
    getGroupIcon(group) {
      const iconMap = {
        'Бытовая техника': '🖥️',
        'Техника для кухни': '🍳',
        'Техника для дома': '🏠',
        'Красота и здоровье': '💅',
        'Косметика': '💄',
        'Уход за волосами': '💇',
        'Уход за телом': '🧴',
        'Уход за лицом': '✨',
        'Товары для дома': '🏺',
        'Декор и интерьер': '🖼️',
        'Освещение': '💡'
      };
      
      return iconMap[group.name] || '📁';
    },
    
    handleSelectGroup(groupId) {
      this.selectedGroupId = groupId;
      this.searchQuery = '';
      this.selectedProduct = null;
    },
    
    handleSearch(query) {
      this.searchQuery = query;
      this.selectedGroupId = null;
      this.selectedProduct = null;
    },
    
    handleSelectProduct(product) {
      this.selectedProduct = product;
    }
  }
};
</script>

<style scoped>
.app-header {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 20px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
  height: 100px;
  flex-shrink: 0;
}

.header-content {
  display: flex;
  flex-direction: row;
  justify-content: flex-start;
  align-items: center;
  max-width: 1400px;
  width: 100%;
  height: 100%;
  margin: 0 auto;
  gap: 250px;
}

.app-header h1 {
  font-size: 28px;
  margin: 0;
  white-space: nowrap;
  flex-shrink: 0;
}

.app-container {
  display: flex;
  height: calc(100vh - 100px);
  overflow: hidden;
}

.sidebar {
  width: 300px;
  background: #f8f9fa;
  border-right: 1px solid #dee2e6;
  display: flex;
  flex-direction: column;
  overflow-y: auto;
}

.sidebar-header {
  padding: 15px;
  border-bottom: 1px solid #dee2e6;
  background: #f8f9fa;
  position: sticky;
  top: 0;
  z-index: 1;
}

.sidebar-header h3 {
  margin: 0;
  color: #495057;
}

.main-content {
  flex: 1;
  overflow-y: auto;
  background: #fff;
  padding: 24px;
}

.details-panel {
  width: 350px;
  background: #f8f9fa;
  border-left: 1px solid #dee2e6;
  overflow-y: auto;
  box-shadow: -2px 0 5px rgba(0,0,0,0.05);
}

.categories-view {
  max-width: 1200px;
  margin: 0 auto;
}

.list-header {
  margin-bottom: 24px;
  padding-bottom: 16px;
  border-bottom: 2px solid #e9ecef;
}

.list-header h2 {
  margin: 0 0 8px 0;
  color: #212529;
  font-size: 28px;
}

.subtitle {
  color: #6c757d;
  font-size: 14px;
}

.subcategories-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 20px;
}

.subcategory-card {
  background: white;
  border: 1px solid #e9ecef;
  border-radius: 12px;
  padding: 24px;
  cursor: pointer;
  transition: all 0.3s ease;
  text-align: center;
}

.subcategory-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 25px rgba(0,0,0,0.1);
  border-color: #667eea;
}

.subcategory-icon {
  font-size: 48px;
  margin-bottom: 16px;
}

.subcategory-name {
  margin: 0 0 8px 0;
  font-size: 18px;
  font-weight: 600;
  color: #212529;
}

.subcategory-count {
  font-size: 13px;
  color: #6c757d;
}

@media (max-width: 768px) {
  .app-header {
    height: auto;
    min-height: 80px;
    padding: 15px;
  }
  
  .header-content {
    flex-direction: column;
    gap: 15px;
    justify-content: center;
  }
  
  .app-header h1 {
    white-space: normal;
    text-align: center;
  }
  
  .app-container {
    height: auto;
  }
  
  .sidebar {
    width: 250px;
  }
  
  .details-panel {
    width: 280px;
  }
  
  .app-header h1 {
    font-size: 20px;
  }
  
  .main-content {
    padding: 16px;
  }
  
  .subcategories-grid {
    grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
    gap: 16px;
  }
}

@media (max-width: 480px) {
  .sidebar {
    width: 100%;
    max-height: 250px;
    border-right: none;
    border-bottom: 1px solid #dee2e6;
  }
  
  .details-panel {
    width: 100%;
    max-height: 300px;
    border-left: none;
    border-top: 1px solid #dee2e6;
  }
}
</style>