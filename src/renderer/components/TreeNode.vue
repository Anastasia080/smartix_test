<template>
  <div class="tree-node">
    <div 
      class="node-item"
      :class="{ 
        'has-children': hasChildren,
        'selected': selectedGroupId === node.id
      }"
      @click="handleClick"
    >
      <span class="expand-icon" v-if="hasChildren" @click.stop="toggleExpand">
        {{ expanded ? '▼' : '▶' }}
      </span>
      <span class="expand-placeholder" v-else></span>
      
      <div class="node-icon">
        <span class="icon-emoji">{{ getGroupIcon(node.name) }}</span>
      </div>
      
      <span class="node-name">{{ node.name }}</span>
      <span class="product-count" v-if="productCount > 0">
        ({{ productCount }})
      </span>
    </div>
    
    <div class="node-children" v-if="expanded && hasChildren">
      <TreeNode 
        v-for="child in childGroups" 
        :key="child.id"
        :node="child"
        :groups="groups"
        :items="items"
        :selectedGroupId="selectedGroupId"
        @select-group="$emit('select-group', $event)"
      />
    </div>
  </div>
</template>

<script>
export default {
  name: 'TreeNode',
  props: {
    node: Object,
    groups: Array,
    items: Array,
    selectedGroupId: Number
  },
  data() {
    return {
      expanded: false
    };
  },
  computed: {
    hasChildren() {
      return this.childGroups.length > 0;
    },
    childGroups() {
      return this.groups.filter(group => group.idParent === this.node.id);
    },
    productCount() {
      return this.items.filter(item => item.idGroup === this.node.id).length;
    }
  },
  methods: {
    getGroupIcon(groupName) {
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
      
      return iconMap[groupName] || '📁';
    },
    
    handleClick() {
      if (!this.hasChildren) {
        this.$emit('select-group', this.node.id);
      } else {
        this.toggleExpand();
        this.$emit('select-group', this.node.id);
      }
    },
    
    toggleExpand() {
      this.expanded = !this.expanded;
    }
  }
};
</script>

<style scoped>
.tree-node {
  margin-left: 0;
}

.node-item {
  display: flex;
  align-items: center;
  padding: 8px 12px;
  cursor: pointer;
  border-radius: 6px;
  transition: all 0.2s;
  gap: 8px;
}

.node-item:hover {
  background: #e9ecef;
}

.node-item.selected {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
}

.node-item.selected .product-count {
  color: rgba(255,255,255,0.8);
}

.expand-icon, .expand-placeholder {
  width: 20px;
  font-size: 10px;
  cursor: pointer;
}

.expand-icon {
  cursor: pointer;
}

.expand-placeholder {
  display: inline-block;
}

.node-icon {
  width: 24px;
  height: 24px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.icon-emoji {
  font-size: 16px;
}

.node-name {
  flex: 1;
  font-size: 14px;
  font-weight: 500;
}

.product-count {
  font-size: 11px;
  color: #6c757d;
  margin-left: auto;
}

.node-children {
  margin-left: 28px;
}
</style>