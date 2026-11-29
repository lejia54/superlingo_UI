<template>
  <div class="scanner-container">
    <!-- 摄像头取景框容器 -->
    <div id="reader" class="reader-box"></div>

    <div class="scanner-tips">
      <p>📱 请将条形码对准取景框，或点击下方从相册选择</p>
    </div>

    <!-- 操作按钮区 -->
    <div class="action-buttons">
      <van-button 
        type="primary" 
        block 
        round 
        color="linear-gradient(to right, #ff9a9e, #fad0c4)"
        @click="triggerFileUpload"
      >
        🖼️ 从相册选择图片识别
      </van-button>
      
      <!-- 隐藏的文件选择输入框 -->
      <input 
        ref="fileInputRef" 
        type="file" 
        accept="image/*" 
        style="display: none" 
        @change="handleFileChange" 
      />
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'
import { Html5Qrcode } from 'html5-qrcode'
import { showToast } from 'vant'

const emit = defineEmits<{
  (e: 'scan-success', barcode: string): void
}>()

const fileInputRef = ref<HTMLInputElement | null>(null)
let html5QrCode: Html5Qrcode | null = null

onMounted(async () => {
  try {
    html5QrCode = new Html5Qrcode('reader')
    const config = { fps: 10, qrbox: { width: 250, height: 150 } }
    
    // 尝试启动后置摄像头
    await html5QrCode.start(
      { facingMode: 'environment' },
      config,
      (decodedText) => {
        handleSuccess(decodedText)
      },
      (_errorMessage) => {
        // 扫码过程中的实时未命中错误无需理会
      }
    )
  } catch (err) {
    console.warn('摄像头启动失败或未授权（网页在非 HTTPS 环境下可能无法调用摄像头）:', err)
  }
})

onUnmounted(async () => {
  if (html5QrCode && html5QrCode.isScanning) {
    try {
      await html5QrCode.stop()
    } catch (e) {
      console.error('停止扫码器失败:', e)
    }
  }
})

const handleSuccess = async (barcode: string) => {
  // 成功识别到条形码，先暂停/关闭摄像头避免重复触发
  if (html5QrCode && html5QrCode.isScanning) {
    try {
      await html5QrCode.stop()
    } catch (e) {
      console.error(e)
    }
  }
  emit('scan-success', barcode.trim())
}

// 触发本地相册文件选择
const triggerFileUpload = () => {
  fileInputRef.value?.click()
}

// 处理相册选中的图片
const handleFileChange = async (event: Event) => {
  const target = event.target as HTMLInputElement
  if (!target.files || target.files.length === 0) return
  
  const file = target.files[0]
  target.value = '' // 清空以便重复选择同一张图

  if (!html5QrCode) {
    html5QrCode = new Html5Qrcode('reader')
  }

  try {
    showToast({ message: '正在解析图片...', duration: 0 })
    
    // 调用 html5-qrcode 的静态文件扫描能力
    const decodedText = await html5QrCode.scanFile(file, true)
    showToast.clear()
    
    if (decodedText) {
      handleSuccess(decodedText)
    }
  } catch (err) {
    showToast.clear()
    console.error('图片条码解析失败详情:', err)
    showToast('未能从图片中识别出条形码，请确保图片清晰')
  }
}
</script>

<style scoped lang="less">
.scanner-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 20px;
  box-sizing: border-box;
  flex: 1;

  .reader-box {
    width: 100%;
    max-width: 400px;
    min-height: 300px;
    background: #000000;
    border-radius: 16px;
    overflow: hidden;
    box-shadow: 0 8px 24px rgba(0, 0, 0, 0.1);
  }

  .scanner-tips {
    margin: 20px 0;
    text-align: center;
    font-size: 13px;
    color: #636e72;
  }

  .action-buttons {
    width: 100%;
    max-width: 320px;
  }
}
</style>