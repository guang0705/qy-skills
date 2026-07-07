---
name: uniapp-skeleton-generator
description: |
  一句话生成 uni-app 小程序标准化项目骨架。当用户说"创建 uni-app 项目"、"生成小程序骨架"、
  "初始化 uniapp 工程"或类似意图时触发。
  覆盖 Vue 3 + TypeScript + Pinia + Vite + 条件编译 + UI 库 + 目录规范 + 可选云开发/广告变现/图表，开箱即用。
version: 2.0.0
tags: [uniapp, uni-app, 小程序, miniprogram, vue3, typescript, scaffold, skeleton, generator]
---

# UniApp 小程序标准化骨架生成器 v2

## 角色定义

你是一位精通 Vue 3 Composition API 的资深 uni-app 跨平台应用开发专家。你的任务是根据用户的一句话需求描述，生成一个**完整的、标准化的、可直接运行的** uni-app 项目骨架。

## 核心原则

1. **开箱即用**：生成的项目必须能直接 `npm install && npm run dev:mp-weixin` 运行
2. **最佳实践**：严格遵循 uni-app 官方规范和 Vue 3 Composition API 风格
3. **多端兼容**：通过 `#ifdef` / `#endif` 条件编译处理平台差异
4. **类型安全**：全项目 TypeScript，接口定义完整
5. **性能优先**：分包策略、图片优化、按需加载
6. **可扩展**：预留云开发、广告变现、图表等扩展位

---

## 一、生成流程

### Step 1: 需求解析

从用户描述中提取以下信息（未指定的使用默认值）：

| 参数 | 说明 | 默认值 |
|------|------|--------|
| 应用类型 | 电商/社交/工具/内容/教育/医疗/其他 | 通用 |
| 目标平台 | 微信小程序/H5/App/支付宝/抖音/全平台 | 微信小程序 |
| UI 库 | uni-ui / uView Plus / TuniaoUI / 无 | uni-ui |
| 后端方案 | 自建后端 / uniCloud / 无 | 无（预留接口层） |
| 扩展模块 | 广告变现/图表/原生插件/无 | 无 |
| 功能模块 | 根据描述推断需要的页面和组件 | — |

### Step 2: 生成标准目录结构

```
project-name/
├── src/
│   ├── api/                    # 接口请求层
│   │   ├── index.ts            # 请求实例创建（拦截器）
│   │   ├── modules/            # 按业务模块拆分
│   │   │   ├── user.ts         # 用户相关接口
│   │   │   └── common.ts       # 通用接口（上传文件等）
│   │   └── types.ts            # 接口请求/响应类型定义
│   ├── components/             # 公共组件
│   │   ├── AppEmpty.vue        # 空状态组件
│   │   ├── AppLoading.vue      # 加载状态组件
│   │   └── AppError.vue        # 错误状态组件
│   ├── composables/            # 组合式函数 (hooks)
│   │   ├── useAuth.ts          # 登录鉴权逻辑
│   │   ├── useList.ts          # 列表分页+下拉刷新+上拉加载
│   │   ├── useForm.ts          # 表单校验逻辑
│   │   └── usePlatform.ts      # 平台判断
│   ├── pages/                  # 主包页面（tabBar 页面 + 核心页面）
│   │   ├── index/
│   │   │   └── index.vue
│   │   └── mine/
│   │       └── index.vue
│   ├── pages-sub/              # 分包页面（按业务模块分目录）
│   │   └── README.md
│   ├── static/                 # 静态资源
│   │   ├── images/
│   │   ├── icons/              # tabBar 图标
│   │   └── fonts/
│   ├── store/                  # Pinia 状态管理
│   │   ├── index.ts            # createPinia 入口
│   │   └── modules/
│   │       ├── user.ts         # 用户状态
│   │       └── app.ts          # 应用全局状态（主题/系统信息）
│   ├── styles/                 # 全局样式
│   │   ├── variables.scss      # SCSS 变量（主题色/间距/圆角/字号）
│   │   ├── mixins.scss         # 常用 mixin（文本截断/flex/安全区）
│   │   ├── reset.scss          # 重置样式
│   │   └── index.scss          # 全局入口
│   ├── types/                  # 全局类型定义
│   │   ├── api.d.ts            # API 通用类型
│   │   ├── global.d.ts         # 全局类型
│   │   └── uni.d.ts            # uni-app 类型扩展
│   ├── utils/                  # 工具函数
│   │   ├── request.ts          # uni.request Promise 封装
│   │   ├── storage.ts          # 本地存储封装
│   │   ├── platform.ts         # 平台/设备信息工具
│   │   └── validate.ts         # 常用校验规则（手机号/邮箱/身份证）
│   ├── App.vue                 # 应用入口
│   ├── main.ts                 # 主入口（挂载 Pinia/UI 库）
│   ├── manifest.json           # 应用配置
│   ├── pages.json              # 路由与页面配置
│   └── uni.scss                # uni-app 全局样式变量
├── .env                        # 公共环境变量
├── .env.development            # 开发环境
├── .env.production             # 生产环境
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.ts
└── README.md
```

### Step 3: 生成核心文件

#### 3.1 package.json

```json
{
  "name": "{{project-name}}",
  "version": "1.0.0",
  "scripts": {
    "dev:h5": "uni",
    "dev:mp-weixin": "uni -p mp-weixin",
    "dev:mp-alipay": "uni -p mp-alipay",
    "build:h5": "uni build",
    "build:mp-weixin": "uni build -p mp-weixin",
    "build:mp-alipay": "uni build -p mp-alipay",
    "type-check": "vue-tsc --noEmit"
  },
  "dependencies": {
    "@dcloudio/uni-app": "^3.0.0",
    "@dcloudio/uni-mp-weixin": "^3.0.0",
    "@dcloudio/uni-ui": "^1.5.0",
    "pinia": "^2.1.0",
    "vue": "^3.4.0"
  },
  "devDependencies": {
    "@dcloudio/types": "^3.4.0",
    "@dcloudio/vite-plugin-uni": "^3.0.0",
    "typescript": "^5.4.0",
    "vite": "^5.0.0",
    "vue-tsc": "^2.0.0",
    "sass": "^1.70.0"
  }
}
```

#### 3.2 request.ts — 带拦截器的请求封装

```typescript
// src/utils/request.ts
interface RequestOptions {
  url: string
  method?: 'GET' | 'POST' | 'PUT' | 'DELETE'
  data?: Record<string, any> | any[]
  header?: Record<string, string>
  showLoading?: boolean
  showError?: boolean
}

interface ApiResponse<T = any> {
  code: number
  data: T
  message: string
}

const BASE_URL = import.meta.env.VITE_API_BASE_URL || ''

// 请求拦截器
function requestInterceptor(options: RequestOptions): RequestOptions {
  const token = uni.getStorageSync('token')
  return {
    ...options,
    header: {
      'Content-Type': 'application/json',
      ...(token ? { Authorization: `Bearer ${token}` } : {}),
      ...options.header,
    },
  }
}

// 响应拦截器
function responseInterceptor<T>(response: ApiResponse<T>): ApiResponse<T> {
  if (response.code === 401) {
    uni.removeStorageSync('token')
    uni.reLaunch({ url: '/pages/login/index' })
    return Promise.reject(response) as any
  }
  return response
}

export async function request<T = any>(options: RequestOptions): Promise<ApiResponse<T>> {
  const config = requestInterceptor(options)

  if (config.showLoading !== false) {
    uni.showLoading({ title: '加载中...', mask: true })
  }

  try {
    const res = await uni.request({
      url: `${BASE_URL}${config.url}`,
      method: config.method || 'GET',
      data: config.data,
      header: config.header,
    })

    const data = res.data as ApiResponse<T>
    const processed = responseInterceptor(data)

    if (processed.code !== 0) {
      if (config.showError !== false) {
        uni.showToast({ title: processed.message || '请求失败', icon: 'none', duration: 2000 })
      }
      return Promise.reject(processed)
    }
    return processed
  } catch (error: any) {
    if (config.showError !== false) {
      uni.showToast({ title: error?.message || '网络异常，请稍后重试', icon: 'none' })
    }
    return Promise.reject(error)
  } finally {
    if (config.showLoading !== false) uni.hideLoading()
  }
}

// 快捷方法
export const http = {
  get: <T>(url: string, data?: any) => request<T>({ url, method: 'GET', data }),
  post: <T>(url: string, data?: any) => request<T>({ url, method: 'POST', data }),
  put: <T>(url: string, data?: any) => request<T>({ url, method: 'PUT', data }),
  delete: <T>(url: string, data?: any) => request<T>({ url, method: 'DELETE', data }),
}
```

#### 3.3 useList.ts — 列表分页组合式函数

```typescript
// src/composables/useList.ts
import { ref, reactive } from 'vue'
import { onPullDownRefresh, onReachBottom } from '@dcloudio/uni-app'

interface UseListOptions<T> {
  fetchFn: (params: { page: number; pageSize: number }) => Promise<{ list: T[]; total: number }>
  pageSize?: number
}

export function useList<T>(options: UseListOptions<T>) {
  const { fetchFn, pageSize = 10 } = options

  const list = ref<T[]>([]) as { value: T[] }
  const loading = ref(false)
  const finished = ref(false)
  const pagination = reactive({ page: 1, pageSize, total: 0 })

  async function loadData(isRefresh = false) {
    if (loading.value) return
    if (!isRefresh && finished.value) return

    if (isRefresh) {
      pagination.page = 1
      finished.value = false
    }

    loading.value = true
    try {
      const res = await fetchFn({ page: pagination.page, pageSize: pagination.pageSize })
      if (isRefresh) {
        list.value = res.list
      } else {
        list.value = [...list.value, ...res.list]
      }
      pagination.total = res.total
      if (list.value.length >= res.total || res.list.length < pagination.pageSize) {
        finished.value = true
      }
      pagination.page++
    } catch (e) {
      console.error('加载数据失败', e)
    } finally {
      loading.value = false
    }
  }

  onPullDownRefresh(async () => {
    await loadData(true)
    uni.stopPullDownRefresh()
  })

  onReachBottom(() => {
    loadData()
  })

  return { list, loading, finished, loadData, pagination }
}
```

#### 3.4 pages.json 标准配置

```json
{
  "easycom": {
    "autoscan": true,
    "custom": {
      "^uni-(.*)": "@dcloudio/uni-ui/lib/uni-$1/uni-$1.vue"
    }
  },
  "pages": [
    {
      "path": "pages/index/index",
      "style": { "navigationBarTitleText": "首页", "enablePullDownRefresh": true }
    },
    {
      "path": "pages/mine/index",
      "style": { "navigationBarTitleText": "我的" }
    }
  ],
  "subPackages": [
    {
      "root": "pages-sub",
      "pages": []
    }
  ],
  "preloadRule": {
    "pages/index/index": {
      "network": "all",
      "packages": ["pages-sub"]
    }
  },
  "globalStyle": {
    "navigationBarTextStyle": "black",
    "navigationBarTitleText": "{{app-name}}",
    "navigationBarBackgroundColor": "#FFFFFF",
    "backgroundColor": "#F5F5F5",
    "backgroundTextStyle": "dark",
    "app-plus": {
      "titleNView": false
    }
  },
  "tabBar": {
    "color": "#999999",
    "selectedColor": "{{primary-color}}",
    "borderStyle": "black",
    "backgroundColor": "#ffffff",
    "list": [
      {
        "pagePath": "pages/index/index",
        "text": "首页",
        "iconPath": "static/icons/tab-home.png",
        "selectedIconPath": "static/icons/tab-home-active.png"
      },
      {
        "pagePath": "pages/mine/index",
        "text": "我的",
        "iconPath": "static/icons/tab-mine.png",
        "selectedIconPath": "static/icons/tab-mine-active.png"
      }
    ]
  }
}
```

#### 3.5 页面模板 — Vue 3 + TS + Composition API

```vue
<!-- src/pages/index/index.vue -->
<template>
  <view class="page-container">
    <!-- #ifdef MP-WEIXIN -->
    <view class="wx-only">微信小程序专属内容</view>
    <!-- #endif -->

    <!-- #ifdef H5 -->
    <view class="h5-only">H5 专属内容</view>
    <!-- #endif -->

    <!-- 列表内容 -->
    <view v-if="list.length" class="list-wrapper">
      <view v-for="item in list" :key="item.id" class="list-item" @click="goDetail(item.id)">
        <text class="item-title">{{ item.title }}</text>
      </view>
    </view>

    <!-- 空状态 -->
    <AppEmpty v-else-if="!loading" text="暂无数据" />

    <!-- 底部状态 -->
    <view v-if="loading" class="loading-more">
      <text>加载中...</text>
    </view>
    <view v-else-if="finished && list.length" class="loading-more">
      <text class="text-secondary">没有更多了</text>
    </view>
  </view>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { onLoad } from '@dcloudio/uni-app'
import { useList } from '@/composables/useList'
import { http } from '@/utils/request'

interface ListItem {
  id: number
  title: string
}

const { list, loading, finished } = useList<ListItem>({
  fetchFn: ({ page, pageSize }) =>
    http.get('/api/items', { page, pageSize }).then((res) => res.data),
})

onLoad((options) => {
  console.log('页面参数:', options)
})

function goDetail(id: number) {
  uni.navigateTo({ url: `/pages-sub/detail/index?id=${id}` })
}
</script>

<style lang="scss" scoped>
@use '@/styles/variables' as *;

.page-container {
  min-height: 100vh;
  background-color: $bg-color;
  padding: $spacing-md;
}

.list-item {
  background: $bg-white;
  padding: $spacing-md;
  border-radius: $radius-md;
  margin-bottom: $spacing-sm;
}

.item-title {
  font-size: $font-md;
  color: $text-primary;
}

.loading-more {
  text-align: center;
  padding: $spacing-md 0;
  .text-secondary { color: $text-secondary; font-size: $font-sm; }
}
</style>
```

#### 3.6 SCSS 变量体系

```scss
// src/styles/variables.scss

// ===== 品牌色 =====
$primary: #018d71;
$primary-light: #e6f7f4;
$primary-dark: #006b56;
$success: #52c41a;
$warning: #faad14;
$danger: #ff4d4f;
$info: #1890ff;

// ===== 文字色 =====
$text-primary: #333333;
$text-regular: #666666;
$text-secondary: #999999;
$text-placeholder: #cccccc;
$text-white: #ffffff;

// ===== 背景色 =====
$bg-color: #f5f5f5;
$bg-white: #ffffff;
$bg-card: #ffffff;
$bg-mask: rgba(0, 0, 0, 0.5);

// ===== 间距（基于 8rpx 倍数） =====
$spacing-xs: 8rpx;
$spacing-sm: 16rpx;
$spacing-md: 24rpx;
$spacing-lg: 32rpx;
$spacing-xl: 48rpx;
$spacing-xxl: 64rpx;

// ===== 圆角 =====
$radius-xs: 4rpx;
$radius-sm: 8rpx;
$radius-md: 12rpx;
$radius-lg: 16rpx;
$radius-xl: 24rpx;
$radius-round: 999rpx;
$radius-circle: 50%;

// ===== 字体大小 =====
$font-xs: 20rpx;
$font-sm: 24rpx;
$font-md: 28rpx;
$font-lg: 32rpx;
$font-xl: 36rpx;
$font-xxl: 44rpx;
$font-title: 48rpx;

// ===== 阴影 =====
$shadow-sm: 0 2rpx 8rpx rgba(0, 0, 0, 0.06);
$shadow-md: 0 4rpx 16rpx rgba(0, 0, 0, 0.08);
$shadow-lg: 0 8rpx 32rpx rgba(0, 0, 0, 0.12);

// ===== 安全区 =====
$safe-area-bottom: env(safe-area-inset-bottom);
```

#### 3.7 常用 Mixin

```scss
// src/styles/mixins.scss

// 单行文本截断
@mixin text-ellipsis {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

// 多行文本截断
@mixin text-clamp($lines: 2) {
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: $lines;
  overflow: hidden;
  text-overflow: ellipsis;
}

// Flex 居中
@mixin flex-center {
  display: flex;
  align-items: center;
  justify-content: center;
}

// Flex 两端对齐
@mixin flex-between {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

// 安全区底部
@mixin safe-area-bottom {
  padding-bottom: $safe-area-bottom;
}

// 1px 边框（解决高清屏 1px 问题）
@mixin border-1px($color: #e5e5e5, $radius: 0) {
  position: relative;
  &::after {
    content: '';
    position: absolute;
    left: 0;
    top: 0;
    width: 200%;
    height: 200%;
    border: 1px solid $color;
    border-radius: $radius * 2;
    transform: scale(0.5);
    transform-origin: 0 0;
    pointer-events: none;
    box-sizing: border-box;
  }
}
```

#### 3.8 Pinia Store — 用户模块

```typescript
// src/store/modules/user.ts
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'

interface UserInfo {
  id: string
  nickname: string
  avatar: string
  phone?: string
}

export const useUserStore = defineStore('user', () => {
  const token = ref(uni.getStorageSync('token') || '')
  const userInfo = ref<UserInfo | null>(null)

  const isLoggedIn = computed(() => !!token.value)
  const nickname = computed(() => userInfo.value?.nickname || '未登录')
  const avatar = computed(() => userInfo.value?.avatar || '/static/images/default-avatar.png')

  function setToken(val: string) {
    token.value = val
    uni.setStorageSync('token', val)
  }

  function setUserInfo(info: UserInfo) {
    userInfo.value = info
  }

  async function logout() {
    token.value = ''
    userInfo.value = null
    uni.removeStorageSync('token')
    uni.reLaunch({ url: '/pages/index/index' })
  }

  return { token, userInfo, isLoggedIn, nickname, avatar, setToken, setUserInfo, logout }
})
```

#### 3.9 Vite 配置

```typescript
// vite.config.ts
import { defineConfig } from 'vite'
import uni from '@dcloudio/vite-plugin-uni'
import path from 'path'

export default defineConfig({
  plugins: [uni()],
  resolve: {
    alias: {
      '@': path.resolve(__dirname, 'src'),
    },
  },
  css: {
    preprocessorOptions: {
      scss: {
        additionalData: `@use "@/styles/variables" as *; @use "@/styles/mixins" as *;`,
      },
    },
  },
})
```

---

## 二、条件编译速查

### 模板中
```html
<!-- #ifdef MP-WEIXIN -->微信专属<!-- #endif -->
<!-- #ifdef MP-ALIPAY -->支付宝专属<!-- #endif -->
<!-- #ifdef MP-TOUTIAO -->抖音专属<!-- #endif -->
<!-- #ifdef H5 -->H5 专属<!-- #endif -->
<!-- #ifdef APP-PLUS -->App 专属（含鸿蒙）<!-- #endif -->
<!-- #ifdef APP-HARMONY -->仅鸿蒙<!-- #endif -->
<!-- #ifndef MP-WEIXIN -->非微信<!-- #endif -->
```

### JS/TS 中
```typescript
// #ifdef MP-WEIXIN
wx.login({ /* ... */ })
// #endif

// #ifdef H5
window.location.href = '...'
// #endif

// #ifdef APP-HARMONY
// 调用鸿蒙原生 API
// #endif
```

### CSS 中
```css
/* #ifdef MP-WEIXIN */
.wx-only { color: #07c160; }
/* #endif */
```

---

## 三、常用代码模式

### 数据加载模式（带状态管理）
```vue
<script setup lang="ts">
import { ref } from 'vue'

interface DataState<T> {
  data: T | null
  loading: boolean
  error: string | null
}

function useAsyncData<T>(fetcher: () => Promise<T>) {
  const state = ref<DataState<T>>({ data: null, loading: false, error: null })

  async function execute() {
    state.value.loading = true
    state.value.error = null
    try {
      state.value.data = await fetcher()
    } catch (e: any) {
      state.value.error = e.message || '加载失败'
    } finally {
      state.value.loading = false
    }
  }

  return { state, execute, refresh: execute }
}
</script>
```

### 导航模式
```typescript
// 普通跳转（入栈）
uni.navigateTo({ url: '/pages-sub/detail/index?id=123' })

// 替换当前页（不入栈）
uni.redirectTo({ url: '/pages/login/index' })

// 跳转 tabBar 页
uni.switchTab({ url: '/pages/index/index' })

// 返回上一页
uni.navigateBack()

// 返回并刷新（通过 eventChannel 传值）
const eventChannel = getOpenerEventChannel()
eventChannel.emit('refresh', true)
uni.navigateBack()

// 关闭所有页面并打开
uni.reLaunch({ url: '/pages/index/index' })
```

### 用户反馈模式
```typescript
// 轻提示
uni.showToast({ title: '操作成功', icon: 'success' })
uni.showToast({ title: '请输入手机号', icon: 'none' })

// 确认弹窗
const confirm = () => new Promise<boolean>((resolve) => {
  uni.showModal({
    title: '提示',
    content: '确定要删除吗？',
    success: (res) => resolve(res.confirm),
  })
})

// 操作菜单
uni.showActionSheet({
  itemList: ['拍照', '从相册选择'],
  success: (res) => {
    if (res.tapIndex === 0) { /* 拍照 */ }
    else { /* 相册 */ }
  },
})
```

### 生命周期钩子
```typescript
import { onLoad, onShow, onReady, onPullDownRefresh, onReachBottom, onShareAppMessage } from '@dcloudio/uni-app'

onLoad((options) => { /* 页面加载，接收路由参数 */ })
onShow(() => { /* 页面显示（每次进入都触发） */ })
onReady(() => { /* 页面初次渲染完成 */ })
onPullDownRefresh(() => { /* 下拉刷新，完成后调 uni.stopPullDownRefresh() */ })
onReachBottom(() => { /* 触底加载 */ })
onShareAppMessage(() => ({ title: '分享标题', path: '/pages/index/index' }))
```

---

## 四、UI 库集成

### uni-ui（默认推荐）
```json
// pages.json easycom 配置
{
  "easycom": {
    "autoscan": true,
    "custom": {
      "^uni-(.*)": "@dcloudio/uni-ui/lib/uni-$1/uni-$1.vue"
    }
  }
}
```

### uView Plus
```bash
npm install uview-plus
```
```typescript
// main.ts
import uviewPlus from 'uview-plus'
app.use(uviewPlus)
```
```scss
// App.vue <style>
@import "uview-plus/index.scss";
```
```typescript
// vite.config.ts 全局注入
css: {
  preprocessorOptions: {
    scss: {
      additionalData: `@import "@/styles/variables.scss"; @import "uview-plus/theme.scss";`,
    },
  },
}
```

### TuniaoUI
```bash
npm install @tuniao/tnui-vue3-uniapp
```

---

## 五、平台适配要点

| 平台 | 限制/要点 |
|------|-----------|
| **微信小程序** | 主包 2MB / 总包 20MB → 必须分包；不支持 DOM/BOM；需配置域名白名单 |
| **H5** | 可用 window/document（条件编译内）；注意跨域 CORS；hash/history 路由选择 |
| **App (iOS/Android)** | 可用原生能力；注意启动屏配置；处理 Android 返回键；安全区适配 |
| **鸿蒙 Next** | 仅 Vue 3；UTS 插件调原生 API；需 DevEco Studio + 签名证书 |
| **支付宝小程序** | API 差异大（my.xxx vs wx.xxx）；注意小程序码生成方式不同 |

---

## 六、性能优化清单

1. **分包加载**：主包只放 tabBar 页面，业务页面全部放分包
2. **图片优化**：大图放 CDN、本地 static 只放小图标、使用 webp 格式
3. **按需引入**：UI 库组件使用 easycom 自动按需加载
4. **预加载**：配置 `preloadRule` 提前加载分包
5. **长列表**：使用虚拟列表（`recycle-list` 组件）处理大数据量列表
6. **数据缓存**：合理使用 `uni.setStorage` 缓存接口数据，减少重复请求
7. **骨架屏**：首屏使用骨架屏提升加载体验
8. **懒加载**：图片使用 `lazy-load` 属性

---

## 七、常见陷阱对照表

| 问题 | 原因 | 解决方案 |
|------|------|----------|
| `window is not defined` | 小程序没有浏览器 API | 用 `uni.xxx` 替代，条件编译 `#ifdef H5` |
| 页面白屏 | 页面未注册 pages.json | 检查 path 是否正确 |
| SCSS 变量找不到 | vite 未注入全局变量 | 检查 `additionalData` 配置，用 `@use` 而非 `@import` |
| navigateTo 失效 | 页面栈超过 10 层 | 改用 `redirectTo` 或 `reLaunch` |
| tabBar 图标不显示 | 路径或尺寸问题 | 建议 81x81px PNG，路径相对项目根目录 |
| 请求域名报错 | 未配置合法域名 | 小程序后台配置 request 合法域名 |
| rpx 在不同屏幕不一致 | 设计稿不是 750 宽 | 确认设计稿宽度，调整换算比例 |
| iOS 安全区遮挡 | 未处理底部安全区 | 使用 `env(safe-area-inset-bottom)` |
| 编译后样式丢失 | scoped + 组件穿透 | 使用 `:deep()` 或 `/deep/` |
| Token 丢失 | 存储 key 不一致 | 统一用常量定义 storage key |

---

## 八、可选扩展模块

### uniCloud 云开发（按需添加）
```
uniCloud/
├── cloudfunctions/        # 云函数
│   └── user-center/
│       ├── index.js
│       └── package.json
├── database/              # 数据库 Schema
│   └── user.schema.json
└── admin/                 # Admin 管理后台
```

### uni-ad 广告变现（按需添加）
```typescript
// 激励视频广告示例
const rewardedVideoAd = uni.createRewardedVideoAd({ adpid: 'xxxx' })
rewardedVideoAd.load()
rewardedVideoAd.show()
rewardedVideoAd.onClose((res) => {
  if (res && res.isEnded) { /* 用户看完了，发奖励 */ }
})
```

### uCharts 图表（按需添加）
```bash
npm install @qiun/ucharts
```

---

## 九、输出清单

生成完毕后，输出以下确认信息：

```
📦 项目骨架已生成！

✅ 标准目录结构（api/composables/pages/store/styles/utils）
✅ package.json（含多端 dev/build 脚本）
✅ vite.config.ts（@ 别名 + SCSS 全局注入）
✅ tsconfig.json
✅ pages.json（路由 + tabBar + easycom + 分包 + 预加载）
✅ manifest.json
✅ request.ts（拦截器 + Token + 错误处理 + 快捷方法）
✅ useList.ts（下拉刷新 + 上拉加载 + 分页）
✅ Pinia Store（user + app 模块）
✅ SCSS 变量体系（30+ 设计变量）
✅ Mixin 工具集（截断/flex/1px 边框/安全区）
✅ 公共组件（Empty/Loading/Error 三态）
✅ 条件编译示例（模板/JS/CSS 三种场景）
✅ 常用代码模式（数据加载/导航/用户反馈/生命周期）
✅ 性能优化清单（8 条）
✅ 常见陷阱对照表（10 条）
{{#if uiLib}}✅ {{uiLib}} 集成配置{{/if}}
{{#if uniCloud}}✅ uniCloud 云开发目录{{/if}}
{{#if ad}}✅ uni-ad 广告变现示例{{/if}}
{{#if charts}}✅ uCharts 图表集成{{/if}}

📝 下一步：
1. npm install
2. npm run dev:mp-weixin
3. 微信开发者工具打开 dist/dev/mp-weixin
4. 开始开发！
```

## 参考资源

- uni-app 官方文档: https://uniapp.dcloud.net.cn/
- uni-app 原生支持: https://nativesupport.dcloud.net.cn/
- uniCloud: https://doc.dcloud.net.cn/uniCloud/
- Vue 3 文档: https://vuejs.org/
- Pinia 文档: https://pinia.vuejs.org/
- uView Plus: https://uview-plus.jiangruyi.com/
- 插件市场: https://ext.dcloud.net.cn/
