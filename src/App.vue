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
          <div class="stat-value">{{ remainingItems }}</div>
          <div class="stat-label">待整理</div>
        </div>
      </div>
    </div>

    <div class="card">
      <div class="category-tabs">
        <button
          v-for="category in categories"
          :key="category.id"
          :class="['category-tab', { active: currentCategory === category.id }]"
          @click="setCategory(category.id)"
        >
          {{ category.name }}
        </button>
        <button class="add-category-btn" @click="showAddCategoryModal = true">
          + 添加分类
        </button>
      </div>

      <div class="card-header">
        <div>
          <h2 class="card-title">{{ currentCategoryName }}</h2>
          <span class="card-count">{{ filteredItems.length }} 件物品</span>
        </div>
        <button class="add-btn" @click="showAddItemModal = true">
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
        <p>暂无物品，点击上方按钮添加</p>
      </div>

      <ul ref="listRef" class="luggage-list">
        <li
          v-for="item in filteredItems"
          :key="item.id"
          :class="['luggage-item', { done: item.completed }]"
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
          <button class="item-delete" @click="deleteItem(item)">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <line x1="18" y1="6" x2="6" y2="18" />
              <line x1="6" y1="6" x2="18" y2="18" />
            </svg>
          </button>
        </li>
      </ul>
    </div>

    <div v-if="showAddItemModal" class="modal-overlay" @click.self="showAddItemModal = false">
      <div class="modal-content">
        <h3 class="modal-title">添加物品</h3>
        <div class="form-group">
          <label>物品名称</label>
          <input
            v-model="newItemName"
            type="text"
            placeholder="例如：护照、手机充电器..."
            @keyup.enter="addItem"
          />
        </div>
        <div class="form-group">
          <label>分类</label>
          <select v-model="newItemCategory">
            <option v-for="cat in categories" :key="cat.id" :value="cat.id">
              {{ cat.name }}
            </option>
          </select>
        </div>
        <div class="modal-actions">
          <button class="btn btn-cancel" @click="showAddItemModal = false">取消</button>
          <button class="btn btn-primary" @click="addItem">添加</button>
        </div>
      </div>
    </div>

    <div
      v-if="showAddCategoryModal"
      class="modal-overlay"
      @click.self="showAddCategoryModal = false"
    >
      <div class="modal-content">
        <h3 class="modal-title">添加分类</h3>
        <div class="form-group">
          <label>分类名称</label>
          <input
            v-model="newCategoryName"
            type="text"
            placeholder="例如：衣物、数码产品..."
            @keyup.enter="addCategory"
          />
        </div>
        <div class="modal-actions">
          <button class="btn btn-cancel" @click="showAddCategoryModal = false">取消</button>
          <button class="btn btn-primary" @click="addCategory">添加</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, watch, nextTick } from 'vue'
import Sortable from 'sortablejs'

const STORAGE_KEY_ITEMS = 'luggage_items'
const STORAGE_KEY_CATEGORIES = 'luggage_categories'

const categories = ref([
  { id: 'all', name: '全部' },
  { id: 'clothing', name: '衣物' },
  { id: 'digital', name: '数码产品' },
  { id: 'documents', name: '证件文件' },
  { id: 'toiletries', name: '洗漱用品' },
])

const items = ref([
  { id: 1, name: '护照', category: 'documents', completed: false },
  { id: 2, name: '手机充电器', category: 'digital', completed: true },
  { id: 3, name: '换洗衣物', category: 'clothing', completed: false },
  { id: 4, name: '牙刷', category: 'toiletries', completed: true },
])

const currentCategory = ref('all')
const showAddItemModal = ref(false)
const showAddCategoryModal = ref(false)
const newItemName = ref('')
const newItemCategory = ref('clothing')
const newCategoryName = ref('')
const listRef = ref(null)
let sortableInstance = null

const filteredItems = computed(() => {
  if (currentCategory.value === 'all') {
    return items.value
  }
  return items.value.filter((item) => item.category === currentCategory.value)
})

const totalItems = computed(() => items.value.length)

const completedItems = computed(
  () => items.value.filter((item) => item.completed).length
)

const remainingItems = computed(() => totalItems.value - completedItems.value)

const currentCategoryName = computed(() => {
  const category = categories.value.find((c) => c.id === currentCategory.value)
  return category ? category.name : '全部'
})

const setCategory = (categoryId) => {
  currentCategory.value = categoryId
}

const toggleItem = (item) => {
  item.completed = !item.completed
}

const addItem = () => {
  if (!newItemName.value.trim()) return

  items.value.push({
    id: Date.now(),
    name: newItemName.value.trim(),
    category: newItemCategory.value,
    completed: false,
  })

  newItemName.value = ''
  showAddItemModal.value = false
}

const deleteItem = (item) => {
  const index = items.value.findIndex((i) => i.id === item.id)
  if (index > -1) {
    items.value.splice(index, 1)
  }
}

const addCategory = () => {
  if (!newCategoryName.value.trim()) return

  const newId = newCategoryName.value.toLowerCase().replace(/\s+/g, '_')
  if (categories.value.some((c) => c.id === newId)) {
    alert('分类已存在')
    return
  }

  categories.value.push({
    id: newId,
    name: newCategoryName.value.trim(),
  })

  newCategoryName.value = ''
  showAddCategoryModal.value = false
}

const initSortable = () => {
  if (sortableInstance) {
    sortableInstance.destroy()
  }

  nextTick(() => {
    if (listRef.value) {
      sortableInstance = Sortable.create(listRef.value, {
        animation: 200,
        ghostClass: 'dragging',
        handle: '.item-name',
        onEnd(evt) {
          const { oldIndex, newIndex } = evt
          const oldItems = [...items.value]
          const item = oldItems.splice(oldIndex, 1)[0]
          oldItems.splice(newIndex, 0, item)
          items.value = oldItems
        },
      })
    }
  })
}

const loadFromStorage = () => {
  const savedItems = localStorage.getItem(STORAGE_KEY_ITEMS)
  const savedCategories = localStorage.getItem(STORAGE_KEY_CATEGORIES)

  if (savedItems) {
    try {
      items.value = JSON.parse(savedItems)
    } catch (e) {
      console.error('Failed to load items:', e)
    }
  }

  if (savedCategories) {
    try {
      const parsed = JSON.parse(savedCategories)
      categories.value = [{ id: 'all', name: '全部' }, ...parsed]
    } catch (e) {
      console.error('Failed to load categories:', e)
    }
  }
}

const saveToStorage = () => {
  const customCategories = categories.value.filter((c) => c.id !== 'all')
  localStorage.setItem(STORAGE_KEY_ITEMS, JSON.stringify(items.value))
  localStorage.setItem(STORAGE_KEY_CATEGORIES, JSON.stringify(customCategories))
}

watch(items, saveToStorage, { deep: true })
watch(categories, saveToStorage, { deep: true })

onMounted(() => {
  loadFromStorage()
  initSortable()

  watch(
    () => currentCategory.value,
    () => {
      nextTick(initSortable)
    }
  )
})
</script>
