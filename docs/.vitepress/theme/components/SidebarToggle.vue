<script setup>
import { onMounted, ref } from 'vue'

const collapsed = ref(false)
const STORAGE_KEY = 'vp-sidebar-collapsed'

function applyState() {
  document.documentElement.classList.toggle(
    'vp-sidebar-collapsed',
    collapsed.value
  )
}

function toggleSidebar() {
  collapsed.value = !collapsed.value
  applyState()
  localStorage.setItem(STORAGE_KEY, String(collapsed.value))
}

onMounted(() => {
  collapsed.value = localStorage.getItem(STORAGE_KEY) === 'true'
  applyState()
})
</script>

<template>
  <button
    class="vp-sidebar-toggle"
    type="button"
    :aria-expanded="!collapsed"
    :aria-label="collapsed ? '展开左侧导航' : '收起左侧导航'"
    :title="collapsed ? '展开左侧导航' : '收起左侧导航'"
    @click="toggleSidebar"
  >
    <span v-if="collapsed">☰</span>
    <span v-else>‹</span>
  </button>
</template>
