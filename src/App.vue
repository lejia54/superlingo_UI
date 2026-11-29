<template>
  <div class="app-container">
    <div class="app-content-wrapper">
      <!-- 顶栏：带可爱风格与右上角登录按钮 -->
      <van-nav-bar
        title="✨ 美亚食安小助手 ✨"
        :left-text="currentView !== 'scanner' ? '返回' : ''"
        :left-arrow="currentView !== 'scanner'"
        @click-left="handleBackToScanner"
        class="custom-nav"
      >
        <template #right>
          <van-button 
            size="small" 
            round 
            type="primary" 
            class="login-btn"
            @click="handleLoginClick"
          >
            👤 登录
          </van-button>
        </template>
      </van-nav-bar>

      <!-- 主视图区域 -->
      <div class="main-view">
        <transition name="fade" mode="out-in">
          <!-- 1. 扫码页 -->
          <Scanner 
            v-if="currentView === 'scanner'" 
            @scan-success="handleScanSuccess" 
          />

          <!-- 2. 商品详情页 -->
          <ProductDetail 
            v-else-if="currentView === 'detail' && productData" 
            :product="productData" 
            @rescan="handleBackToScanner" 
          />

          <!-- 3. 404 / 异常空白页 -->
          <div v-else-if="currentView === 'not-found'" class="empty-view">
            <van-empty description="哎呀，这个商品还没有被录入哦~" />
            <div class="empty-action">
              <van-button 
                color="linear-gradient(to right, #ff9a9e, #fad0c4)" 
                round 
                block 
                @click="handleBackToScanner"
              >
                返回重新扫码
              </van-button>
            </div>
          </div>
        </transition>
      </div>

      <!-- 底部固定版权与你的邮箱 -->
      <footer class="app-footer">
        <p>💌 联系作者: <a href="mailto:fenglejia54@gmail.com">fenglejia54@gmail.com</a></p>
      </footer>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { showLoadingToast, closeToast, showToast } from 'vant'
import { fetchProductByBarcode } from './api'
import type { Product } from './types'
import Scanner from './Scanner.vue'
import ProductDetail from './ProductDetail.vue'

type ViewState = 'scanner' | 'detail' | 'not-found'

const currentView = ref<ViewState>('scanner')
const productData = ref<Product | null>(null)
let isRequesting = false

// 处理扫码成功
const handleScanSuccess = async (barcode: string) => {
  if (isRequesting) return
  isRequesting = true

  const toast = showLoadingToast({
    message: '正在努力寻找商品...',
    forbidClick: true,
    duration: 0
  })

  const controller = new AbortController()
  const timeoutId = setTimeout(() => controller.abort(), 12000)

  try {
    const url = `https://superlingo-server.onrender.com/api/v1/scan/${encodeURIComponent(barcode)}`
    const response = await fetch(url, {
      method: 'GET',
      headers: { 'Accept': 'application/json' },
      signal: controller.signal
    })
    
    clearTimeout(timeoutId)
    closeToast()

    if (response.status === 404) {
      productData.value = null
      currentView.value = 'not-found'
      return
    }

    const res = await response.json()
    const product = res.product || (res.code === 200 ? res.data : null)

    if (product) {
      productData.value = product
      currentView.value = 'detail'
    } else {
      currentView.value = 'not-found'
    }
  } catch (err: any) {
    clearTimeout(timeoutId)
    closeToast()
    
    if (err.name === 'AbortError') {
      showToast('请求有点慢，后端服务正在唤醒中，请重试~')
    } else {
      console.error('Scan request error:', err)
      showToast('网络开小差啦，请检查网络重试')
    }
    currentView.value = 'scanner'
  } finally {
    isRequesting = false
  }
}

const handleBackToScanner = () => {
  productData.value = null
  currentView.value = 'scanner'
}

const handleLoginClick = () => {
  showToast('登录功能正在赶来中~ ✨')
}
</script>

<style scoped lang="less">
.app-container {
  min-height: 100vh;
  background-color: #fff0f3; /* 少女粉/马卡龙浅灰色调 */
  display: flex;
  justify-content: center;
  align-items: flex-start;

  .app-content-wrapper {
    width: 100%;
    max-width: 600px;
    min-height: 100vh;
    background-color: #fcfcfc;
    display: flex;
    flex-direction: column;
    box-shadow: 0 0 30px rgba(255, 154, 158, 0.15);
    box-sizing: border-box;

    .custom-nav {
      background-color: #ffffff;
      flex-shrink: 0;
      border-bottom: 1px solid #ffe3e6;

      :deep(.van-nav-bar__title) {
        font-weight: 700;
        color: #d63031;
        font-size: 16px;
      }

      .login-btn {
        background: linear-gradient(135deg, #ff9a9e 0%, #fad0c4 100%);
        border: none;
        font-weight: 600;
        font-size: 12px;
        padding: 0 12px;
        height: 28px;
        box-shadow: 0 2px 8px rgba(255, 154, 158, 0.4);
      }
    }

    .main-view {
      flex: 1;
      display: flex;
      flex-direction: column;
      position: relative;
      overflow-y: auto;

      .empty-view {
        flex: 1;
        display: flex;
        flex-direction: column;
        justify-content: center;
        align-items: center;
        padding: 40px 20px;

        .empty-action {
          width: 100%;
          max-width: 300px;
          margin-top: 24px;
        }
      }
    }

    .app-footer {
      text-align: center;
      padding: 14px;
      font-size: 12px;
      color: #b2bec3;
      background: #fafafa;
      border-top: 1px solid #f1f2f6;

      a {
        color: #ff6b81;
        text-decoration: none;
        font-weight: 600;

        &:hover {
          text-decoration: underline;
        }
      }
    }
  }
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.25s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>