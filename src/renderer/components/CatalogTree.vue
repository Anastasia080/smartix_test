<template>
  <div class="catalog-tree">
    <div class="tree-content">
      <TreeNode 
        v-for="group in rootGroups" 
        :key="group.id"
        :node="group"
        :groups="groups"
        :items="items"
        :selectedGroupId="selectedGroupId"
        @select-group="$emit('select-group', $event)"
      />
    </div>
  </div>
</template>

<script>
import TreeNode from './TreeNode.vue';

export default {
  name: 'CatalogTree',
  components: {
    TreeNode
  },
  props: {
    groups: Array,
    items: Array,
    selectedGroupId: Number
  },
  computed: {
    rootGroups() {
      return this.groups.filter(group => group.idParent === null);
    }
  }
};
</script>

<style scoped>
.catalog-tree {
  height: 100%;
  overflow-y: auto;
}

.tree-content {
  padding: 10px;
}
</style>