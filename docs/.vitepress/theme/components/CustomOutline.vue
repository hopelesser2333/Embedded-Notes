<script setup>
import {
  ref,
  computed,
  onMounted,
  onBeforeUnmount,
  nextTick,
  watch
} from 'vue'
import { useData } from 'vitepress'

const { page } = useData()

const headings = ref([])
const collapsed = ref(new Set())
const activeId = ref('')

let observer

// 根据 Markdown 标题建立树形关系
function collectHeadings() {
  const elements = document.querySelectorAll(
    '.vp-doc h2[id], .vp-doc h3[id], .vp-doc h4[id], .vp-doc h5[id], .vp-doc h6[id]'
  )

  const result = []
  const stack = []

  elements.forEach((element) => {
    const level = Number(element.tagName.substring(1))

    while (
      stack.length &&
      stack[stack.length - 1].level >= level
    ) {
      stack.pop()
    }

    const parent = stack[stack.length - 1]

    const item = {
      id: element.id,
      title: element.textContent.trim(),
      level,
      hasChildren: false
    }

    if (parent) {
      parent.hasChildren = true
    }

    result.push(item)
    stack.push(item)
  })

  headings.value = result
}

// 计算当前应该显示的目录项
const visibleHeadings = computed(() => {
  const result = []
  let hiddenAtLevel = Infinity

  for (const item of headings.value) {
    // 当前标题属于某个已折叠父级
    if (item.level > hiddenAtLevel) {
      continue
    }

    // 到达同级或更高级标题，结束之前的折叠范围
    if (item.level <= hiddenAtLevel) {
      hiddenAtLevel = Infinity
    }

    result.push(item)

    if (
      item.hasChildren &&
      collapsed.value.has(item.id)
    ) {
      hiddenAtLevel = item.level
    }
  }

  return result
})

// 展开或折叠指定父级
function toggleItem(id) {
  const next = new Set(collapsed.value)

  if (next.has(id)) {
    next.delete(id)
  } else {
    next.add(id)
  }

  collapsed.value = next
}

// 初始化当前阅读位置监听
function setupObserver() {
  observer?.disconnect()

  if (!headings.value.length) return

  observer = new IntersectionObserver(
    (entries) => {
      const visible = entries
        .filter((entry) => entry.isIntersecting)
        .sort(
          (a, b) =>
            a.boundingClientRect.top -
            b.boundingClientRect.top
        )

      if (visible.length) {
        activeId.value = visible[0].target.id
      }
    },
    {
      rootMargin: '-10% 0px -80% 0px',
      threshold: 0
    }
  )

  headings.value.forEach((item) => {
    const element = document.getElementById(item.id)

    if (element) {
      observer.observe(element)
    }
  })
}

// 初始化
async function refreshOutline() {
  await nextTick()

  collectHeadings()
  collapsed.value = new Set()
  activeId.value = ''

  setupObserver()
}

onMounted(refreshOutline)

watch(
  () => page.value.relativePath,
  refreshOutline
)

onBeforeUnmount(() => {
  observer?.disconnect()
})
</script>

<template>
  <div
    v-if="headings.length"
    class="custom-outline"
  >
    <div class="custom-outline-title">
      本页目录
    </div>

    <ul class="custom-outline-list">
      <li
        v-for="item in visibleHeadings"
        :key="item.id"
        class="custom-outline-item"
      >
        <div
          class="custom-outline-row"
          :style="{
            paddingLeft: `${(item.level - 2) * 14}px`
          }"
        >
          <button
            v-if="item.hasChildren"
            class="custom-outline-toggle"
            type="button"
            :aria-expanded="!collapsed.has(item.id)"
            @click="toggleItem(item.id)"
          >
            {{ collapsed.has(item.id) ? '▸' : '▾' }}
          </button>

          <span
            v-else
            class="custom-outline-spacer"
          />

          <a
            :href="`#${item.id}`"
            :class="{
              active: activeId === item.id
            }"
          >
            {{ item.title }}
          </a>
        </div>
      </li>
    </ul>
  </div>
</template>
