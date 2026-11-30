<script setup>
import DefaultTheme from 'vitepress/theme'
import SidebarToggle from './components/SidebarToggle.vue'
import CustomOutline from './components/CustomOutline.vue'

const { Layout } = DefaultTheme
</script>

<template>
  <Layout>
    <!-- 左侧导航收起按钮 -->
    <template #layout-top>
      <SidebarToggle />
    </template>

    <!-- 自定义右侧目录 -->
    <template #aside-outline-before>
      <CustomOutline />
    </template>
  </Layout>
</template>
