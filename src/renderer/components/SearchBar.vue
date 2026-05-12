<template>
  <div class="search-bar">
    <div class="search-container">
      <span class="search-icon">🔍</span>
      <input 
        type="text" 
        v-model="searchQuery"
        @input="handleSearch"
        placeholder="Поиск товаров по названию или описанию..."
        class="search-input"
      />
      <button 
        v-if="searchQuery" 
        @click="clearSearch" 
        class="clear-btn"
        title="Очистить"
      >
        ✕
      </button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'SearchBar',
  data() {
    return {
      searchQuery: ''
    };
  },
  methods: {
    handleSearch() {
      this.$emit('search', this.searchQuery);
    },
    clearSearch() {
      this.searchQuery = '';
      this.handleSearch();
    }
  }
};
</script>

<style scoped>
.search-bar {
  width: 100%;
  max-width: 500px;
  min-width: 250px;
  flex: 1;
}

.search-container {
  position: relative;
  display: flex;
  align-items: center;
}

.search-icon {
  position: absolute;
  left: 16px;
  font-size: 16px;
  pointer-events: none;
  opacity: 0.7;
}

.search-input {
  width: 100%;
  padding: 12px 45px 12px 45px;
  border: 2px solid rgba(255,255,255,0.3);
  border-radius: 30px;
  background: rgba(255,255,255,0.15);
  color: white;
  font-size: 14px;
  transition: all 0.3s;
}

.search-input::placeholder {
  color: rgba(255,255,255,0.7);
}

.search-input:focus {
  outline: none;
  background: rgba(255,255,255,0.25);
  border-color: rgba(255,255,255,0.6);
}

.clear-btn {
  position: absolute;
  right: 12px;
  background: rgba(255,255,255,0.2);
  border: none;
  color: white;
  width: 26px;
  height: 26px;
  border-radius: 50%;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 14px;
  transition: all 0.2s;
}

.clear-btn:hover {
  background: rgba(255,255,255,0.4);
  transform: scale(1.1);
}

@media (max-width: 768px) {
  .search-bar {
    max-width: 100%;
  }
  
  .search-input {
    font-size: 13px;
    padding: 10px 40px 10px 40px;
  }
}
</style>