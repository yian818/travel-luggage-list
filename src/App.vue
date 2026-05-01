<template>
  <div class="app-container">
    <header>
      <h1>🧳 假期出行行李规划</h1>
      <p>轻松整理您的旅行必备物品</p>
    </header>

    <div class="card">
      <div class="stats-bar">
        <div class="stat-item">
          <div class="stat-value">{{ totalItems }}</div>
          <div class="stat-label">总物品</div>
        </div>
        <div class="stat-item">
          <div class="stat-value">{{ completedItems }}</div>
          <div class="stat-label">已整理</div>
        </div>
        <div class="stat-item">
          <div class="stat-value">{{ completionRate }}%</div>
          <div class="stat-label">完成率</div>
        </div>
      </div>
    </div>

    <div class="card">
      <div class="category-tabs">
        <button
          v-for="category in categories"
          :key="category.id"
          :class="['category-tab', { active: currentCategory === category.id }]"
          @click="handleCategoryChange(category.id)"
        >
          {{ category.name }}
          <span v-if="category.id !== 'all'" class="tab-count">
            {{ getCategoryCount(category.id) }}
          </span>
        </button>
        <button class="add-category-btn" @click="showAddCategoryModal = true">
          + 添加分类
        </button>
      </div>

      <div class="card-header">
        <div>
          <h2 class="card-title">{{ currentCategoryName }}</h2>
          <span class="card-count">
            {{ filteredItems.length }} 件物品
            <span v-if="filteredItems.length > 0" class="completion-badge">
              ({{ getFilteredCompletedCount() }}/{{ filteredItems.length }}已完成)
            </span>
          </span>
        </div>
        <button class="add-btn" @click="openAddItemModal">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <line x1="12" y1="5" x2="12" y2="19" />
            <line x1="5" y1="12" x2="19" y2="12" />
          </svg>
          添加物品
        </button>
      </div>

      <div v-if="filteredItems.length === 0" class="empty-state">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
          <path d="M20 7h-9M14 17H5m11-5l2.5 2.5" />
          <circle cx="12" cy="12" r="3" />
        </svg>
        <p>{{ emptyStateText }}</p>
      </div>

      <TransitionGroup name="list" tag="ul" ref="listRef" class="luggage-list">
        <li
          v-for="item in filteredItems"
          :key="item.id"
          :class="['luggage-item', { done: item.completed, dragging: draggingId === item.id }]"
          :data-id="item.id"
        >
          <div
            :class="['item-checkbox', { checked: item.completed }]"
            @click="toggleItem(item)"
          >
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3">
              <polyline points="20 6 9 17 4 12" />
            </svg>
          </div>
          <span class="item-name">{{ item.name }}</span>
          <span class="item-category-tag">{{ getCategoryName(item.category) }}</span>
          <button class="item-delete" @click="deleteItem(item)">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <line x1="18" y1="6" x2="6" y2="18" />
              <line x1="6" y1="6" x2="18" y2="18" />
            </svg>
          </button>
        </li>
      </TransitionGroup>
    </div>

    <div v-if="showAddItemModal" class="modal-overlay" @click.self="closeAddItemModal">
      <div class="modal-content">
        <h3 class="modal-title">添加物品</h3>
        <div class="form-group">
          <label>物品名称</label>
          <input
            ref="itemInputRef"
            v-model="newItemName"
            type="text"
            placeholder="例如：护照、手机充电器..."
            @keyup.enter="addItem"
          />
        </div>
        <div class="form-group">
          <label>分类</label>
          <select v-model="newItemCategory">
            <option v-for="cat in selectableCategories" :key="cat.id" :value="cat.id">
              {{ cat.name }}
            </option>
          </select>
        </div>
        <div class="modal-actions">
          <button class="btn btn-cancel" @click="closeAddItemModal">取消</button>
          <button class="btn btn-primary" @click="addItem">添加</button>
        </div>
      </div>
    </div>

    <div v-if="showAddCategoryModal" class="modal-overlay" @click.self="closeAddCategoryModal">
      <div class="modal-content">
        <h3 class="modal-title">添加分类</h3>
        <div class="form-group">
          <label>分类名称</label>
          <input
            ref="categoryInputRef"
            v-model="newCategoryName"
            type="text"
            placeholder="例如：衣物、数码产品..."
            @keyup.enter="addCategory"
          />
        </div>
        <div class="modal-actions">
          <button class="btn btn-cancel" @click="closeAddCategoryModal">取消</button>
          <button class="btn btn-primary" @click="addCategory">添加</button>
        </div>
      </div>
    </div>

    <div v-if="showToast" class="toast" :class="toastType">
      {{ toastMessage }}
    </div>
  </div>
</template>

<script setup>import { ref, computed, onMounted, watch, nextTick, onUnmounted } from 'vue';
import Sortable from 'sortablejs';
const STORAGE_KEY_ITEMS = 'luggage_items_v2';
const STORAGE_KEY_CATEGORIES = 'luggage_categories_v2';
const categories = ref([
 { id: 'all', name: '全部' },
 { id: 'clothing', name: '衣物' },
 { id: 'digital', name: '数码产品' },
 { id: 'documents', name: '证件文件' },
 { id: 'toiletries', name: '洗漱用品' },
]);
const items = ref([
 { id: 1, name: '护照', category: 'documents', completed: false },
 { id: 2, name: '手机充电器', category: 'digital', completed: true },
 { id: 3, name: '换洗衣物', category: 'clothing', completed: false },
 { id: 4, name: '牙刷', category: 'toiletries', completed: true },
]);
const currentCategory = ref('all');
const showAddItemModal = ref(false);
const showAddCategoryModal = ref(false);
const newItemName = ref('');
const newItemCategory = ref('clothing');
const newCategoryName = ref('');
const listRef = ref(null);
const itemInputRef = ref(null);
const categoryInputRef = ref(null);
const draggingId = ref(null);
const showToast = ref(false);
const toastMessage = ref('');
const toastType = ref('success');
let sortableInstance = null;
const selectableCategories = computed(() => {
 return categories.value.filter((c) => c.id !== 'all');
});
const filteredItems = computed(() => {
 if (currentCategory.value === 'all') {
 return items.value;
 }
 return items.value.filter((item) => item.category === currentCategory.value);
});
const totalItems = computed(() => items.value.length);
const completedItems = computed(() => items.value.filter((item) => item.completed).length);
const remainingItems = computed(() => totalItems.value - completedItems.value);
const completionRate = computed(() => {
 if (totalItems.value === 0)
 return 0;
 return Math.round((completedItems.value / totalItems.value) * 100);
});
const currentCategoryName = computed(() => {
 const category = categories.value.find((c) => c.id === currentCategory.value);
 return category ? category.name : '全部';
});
const emptyStateText = computed(() => {
 if (currentCategory.value === 'all') {
 return '暂无物品，点击上方按钮添加您的行李清单';
 }
 return `当前分类暂无物品，点击上方按钮添加`;
});
const getCategoryCount = (categoryId) => {
 return items.value.filter((item) => item.category === categoryId).length;
};
const getFilteredCompletedCount = () => {
 return filteredItems.value.filter((item) => item.completed).length;
};
const getCategoryName = (categoryId) => {
 const category = categories.value.find((c) => c.id === categoryId);
 return category ? category.name : '';
};
const showToastMessage = (message, type = 'success') => {
 toastMessage.value = message;
 toastType.value = type;
 showToast.value = true;
 setTimeout(() => {
 showToast.value = false;
 }, 2000);
};
const handleCategoryChange = (categoryId) => {
 if (currentCategory.value === categoryId)
 return;
 currentCategory.value = categoryId;
};
const toggleItem = (item) => {
 item.completed = !item.completed;
 showToastMessage(item.completed ? '已标记为已整理' : '已取消标记');
};
const openAddItemModal = () => {
 showAddItemModal.value = true;
 nextTick(() => {
 itemInputRef.value?.focus();
 });
};
const closeAddItemModal = () => {
 showAddItemModal.value = false;
 newItemName.value = '';
};
const addItem = () => {
 const name = newItemName.value.trim();
 if (!name) {
 showToastMessage('请输入物品名称', 'error');
 return;
 }
 const item = {
 id: Date.now(),
 name,
 category: newItemCategory.value,
 completed: false,
 };
 items.value.push(item);
 showToastMessage(`已添加「${name}」`);
 closeAddItemModal();
 nextTick(() => {
 initSortable(true);
 });
};
const deleteItem = (item) => {
 const index = items.value.findIndex((i) => i.id === item.id);
 if (index > -1) {
 items.value.splice(index, 1);
 showToastMessage(`已删除「${item.name}」`);
 }
};
const closeAddCategoryModal = () => {
 showAddCategoryModal.value = false;
 newCategoryName.value = '';
};
const addCategory = () => {
 const name = newCategoryName.value.trim();
 if (!name) {
 showToastMessage('请输入分类名称', 'error');
 return;
 }
 const newId = name.toLowerCase().replace(/\s+/g, '_');
 if (categories.value.some((c) => c.id === newId)) {
 showToastMessage('分类已存在', 'error');
 return;
 }
 categories.value.push({
 id: newId,
 name,
 });
 showToastMessage(`已添加分类「${name}」`);
 closeAddCategoryModal();
};
const initSortable = (force = false) => {
 if (sortableInstance && !force) {
 return;
 }
 if (sortableInstance) {
 sortableInstance.option('disabled', true);
 sortableInstance.destroy();
 sortableInstance = null;
 }
 nextTick(() => {
 if (!listRef.value)
 return;
 sortableInstance = Sortable.create(listRef.value, {
 animation: 200,
 ghostClass: 'dragging',
 dragClass: 'drag-class',
 chosenClass: 'chosen',
 handle: '.item-name',
 delay: 150,
 delayOnTouchOnly: true,
 touchStartThreshold: 3,
 onStart(evt) {
 const itemEl = evt.item;
 const itemId = parseInt(itemEl.getAttribute('data-id'));
 draggingId.value = itemId;
 },
 onEnd(evt) {
 draggingId.value = null;
 const { oldIndex, newIndex } = evt;
 if (oldIndex === newIndex || oldIndex === -1 || newIndex === -1) {
 return;
 }
 const activeCategory = currentCategory.value;
 const currentItems = activeCategory === 'all'
 ? items.value
 : items.value.filter((item) => item.category === activeCategory);
 const movedItem = currentItems[oldIndex];
 const allItems = [...items.value];
 const sourceIndex = allItems.findIndex((item) => item.id === movedItem.id);
 allItems.splice(sourceIndex, 1);
 const targetIndex = allItems
 .map((item) => activeCategory === 'all' || item.category === activeCategory)
 .reduce((acc, match, idx) => {
 if (match && acc.count <= newIndex) {
 acc.finalIdx = idx;
 acc.count++;
 }
 return acc;
 }, { count: 0, finalIdx: allItems.length }).finalIdx;
 allItems.splice(targetIndex, 0, movedItem);
 items.value = allItems;
 showToastMessage('排序已更新');
 },
 });
 });
};
const loadFromStorage = () => {
 try {
 const savedItems = localStorage.getItem(STORAGE_KEY_ITEMS);
 const savedCategories = localStorage.getItem(STORAGE_KEY_CATEGORIES);
 if (savedItems) {
 const parsedItems = JSON.parse(savedItems);
 if (Array.isArray(parsedItems)) {
 items.value = parsedItems;
 }
 }
 if (savedCategories) {
 const parsedCategories = JSON.parse(savedCategories);
 if (Array.isArray(parsedCategories)) {
 categories.value = [{ id: 'all', name: '全部' }, ...parsedCategories];
 }
 }
 showToastMessage('数据已恢复', 'info');
 }
 catch (e) {
 console.error('Failed to load data from storage:', e);
 showToastMessage('数据恢复失败，使用默认数据', 'warning');
 }
};
const saveToStorage = () => {
 try {
 const customCategories = categories.value.filter((c) => c.id !== 'all');
 localStorage.setItem(STORAGE_KEY_ITEMS, JSON.stringify(items.value));
 localStorage.setItem(STORAGE_KEY_CATEGORIES, JSON.stringify(customCategories));
 }
 catch (e) {
 console.error('Failed to save data to storage:', e);
 showToastMessage('数据保存失败', 'error');
 }
};
watch(items, saveToStorage, { deep: true });
watch(categories, saveToStorage, { deep: true });
onMounted(() => {
 loadFromStorage();
 initSortable();
});
onUnmounted(() => {
 if (sortableInstance) {
 sortableInstance.destroy();
 }
});
</script>

<style scoped>
.list-enter-active,
.list-leave-active {
  transition: all 0.3s ease;
}

.list-enter-from {
  opacity: 0;
  transform: translateX(-30px);
}

.list-leave-to {
  opacity: 0;
  transform: translateX(30px);
}

.list-move {
  transition: transform 0.3s ease;
}

.drag-class {
  opacity: 0.8;
  transform: scale(1.02);
}

.chosen {
  transform: scale(1.02);
}

.tab-count {
  background: rgba(255, 255, 255, 0.3);
  padding: 2px 8px;
  border-radius: 10px;
  font-size: 0.75rem;
  margin-left: 4px;
}

.item-category-tag {
  background: #e8e8e8;
  padding: 4px 10px;
  border-radius: 12px;
  font-size: 0.75rem;
  color: #666;
  margin-right: 10px;
}

.completion-badge {
  font-size: 0.8rem;
  color: #667eea;
  font-weight: 500;
}

.toast {
  position: fixed;
  bottom: 30px;
  left: 50%;
  transform: translateX(-50%);
  background: #333;
  color: white;
  padding: 12px 24px;
  border-radius: 8px;
  font-size: 0.9rem;
  z-index: 2000;
  animation: slideUp 0.3s ease;
}

.toast.success {
  background: linear-gradient(135deg, #10b981, #059669);
}

.toast.error {
  background: linear-gradient(135deg, #ef4444, #dc2626);
}

.toast.warning {
  background: linear-gradient(135deg, #f59e0b, #d97706);
}

.toast.info {
  background: linear-gradient(135deg, #3b82f6, #2563eb);
}

@keyframes slideUp {
  from {
    opacity: 0;
    transform: translateX(-50%) translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateX(-50%) translateY(0);
  }
}
</style>
