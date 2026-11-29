<template>
  <div class="cute-detail-container">
    <!-- 上半部分：核心商品萌趣卡片 -->
    <div class="card core-card">
      <div class="card-tip" v-if="novaInfo">
        💡 小科普：加工程度按 1 至 4 级递增，1为未加工，2为烹饪原料，3为加工食品，4为超加工食品。
      </div>

      <div class="core-content">
        <!-- 左侧图 -->
        <div class="img-wrapper" v-if="product.imageUrl">
          <img :src="product.imageUrl" :alt="product.nameZh || product.nameEn" />
        </div>
        
        <!-- 右侧文 -->
        <div class="info-wrapper">
          <div class="brand-badge" v-if="cleanBrand">
            ✨ {{ cleanBrand }}
          </div>
          <div class="product-name-zh" v-if="product.nameZh">
            {{ product.nameZh }}
          </div>
          <div class="product-name-en" v-if="product.nameEn">
            {{ product.nameEn }}
          </div>
          <div class="barcode-text" v-if="product.barcode">
            barcode: <span>{{ product.barcode }}</span>
          </div>
          <div class="meta-row" v-if="product.quantity || product.source">
            <span class="meta-tag" v-if="product.quantity">📦 {{ product.quantity }}</span>
            <span class="meta-tag source-tag" v-if="product.source">🏷️ 来源: {{ product.source }}</span>
          </div>
          <div class="nova-tag-wrapper" v-if="novaInfo">
            <span class="nova-badge" :style="{ backgroundColor: novaInfo.bg, color: novaInfo.color }">
              {{ novaInfo.text }}
            </span>
          </div>
        </div>
      </div>
    </div>

    <!-- 下半部分：Tab 详细信息卡片 -->
    <div class="card tab-card" v-if="hasAnyTabContent">
      <van-tabs v-model:active="activeTab" color="#ff7979" title-active-color="#ff7979" line-width="30px">
        <!-- 成分列表 -->
        <van-tab title="🥗 成分列表" v-if="parsedIngredients.length > 0">
          <div class="tab-content-padded">
            <div 
              class="ingredient-item" 
              v-for="(item, index) in parsedIngredients" 
              :key="index"
            >
              <div 
                class="progress-bg" 
                v-if="item.hasPercent" 
                :style="{ width: `${Math.min(item.percent, 100)}%` }"
              ></div>
              <div class="ingredient-text">{{ item.text }}</div>
              <div class="ingredient-percent" v-if="item.hasPercent">
                {{ item.percentStr }}
              </div>
            </div>
          </div>
        </van-tab>

        <!-- 原料来源 -->
        <van-tab title="🌾 原料来源" v-if="product.origins">
          <div class="tab-content-padded plain-card-box">
            <div class="cute-text-content">🌱 {{ product.origins }}</div>
          </div>
        </van-tab>

        <!-- 所属类别 -->
        <van-tab title="🏷️ 类别" v-if="parsedCategories.length > 0">
          <div class="tab-content-padded">
            <div class="tags-matrix">
              <span 
                class="category-tag" 
                v-for="(cat, idx) in parsedCategories" 
                :key="idx"
                :style="{
                  backgroundColor: categoryColors[idx % categoryColors.length].bg,
                  color: categoryColors[idx % categoryColors.length].color
                }"
              >
                # {{ cat }}
              </span>
            </div>
          </div>
        </van-tab>

        <!-- 可售国家 -->
        <van-tab title="🌍 可售国家" v-if="cleanCountries">
          <div class="tab-content-padded plain-card-box">
            <div class="cute-text-content">✈️ 销售地区: {{ cleanCountries }}</div>
          </div>
        </van-tab>
      </van-tabs>
    </div>

    <!-- 底部继续扫码按钮 -->
    <div class="footer-action">
      <van-button 
        class="re-scan-btn"
        color="linear-gradient(to right, #ff9a9e, #fad0c4)" 
        round 
        block 
        @click="$emit('rescan')"
      >
        📷 继续扫一扫
      </van-button>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'
import type { Product } from './types'

const props = defineProps<{
  product: Product
}>()

defineEmits<{
  (e: 'rescan'): void
}>()

const activeTab = ref(0)

const stripBrackets = (str?: string) => {
  if (!str) return ''
  return str.replace(/^\[|\]$/g, '').trim()
}

const cleanBrand = computed(() => {
  if (!props.product.brands) return ''
  return props.product.brands.replace(/品牌/g, '').trim()
})

const novaInfo = computed(() => {
  const group = props.product.novaGroup
  if (group === undefined || group === null || group === 0) return null
  switch (group) {
    case 1:
      return { bg: '#e8f5e9', color: '#2e7d32', text: '🟢 加工程度 1级（未加工）' }
    case 2:
      return { bg: '#fffde7', color: '#f57f17', text: '🟡 加工程度 2级（烹饪原料）' }
    case 3:
      return { bg: '#fff3e0', color: '#ef6c00', text: '🟠 加工程度 3级（加工食品）' }
    case 4:
      return { bg: '#ffebee', color: '#c62828', text: '🔴 加工程度 4级（超加工食品）' }
    default:
      return null
  }
})

const parsedIngredients = computed(() => {
  const cleaned = stripBrackets(props.product.ingredients)
  if (!cleaned) return []
  
  const rawList = cleaned.split(/[,;，；]/).map(s => s.trim()).filter(Boolean)
  const regex = /(\d+(?:\.\d+)?%)/

  return rawList.map(item => {
    const match = item.match(regex)
    let percentNum = 0
    if (match) {
      percentNum = parseFloat(match[1])
    }
    return {
      text: item,
      hasPercent: !!match,
      percent: percentNum,
      percentStr: match ? match[1] : ''
    }
  })
})

const parsedCategories = computed(() => {
  const cleaned = stripBrackets(props.product.categoriesTags)
  if (!cleaned) return []
  return cleaned.split(/[,，]/).map(s => s.trim()).filter(Boolean)
})

const cleanCountries = computed(() => {
  return stripBrackets(props.product.countriesTags)
})

// 马卡龙柔和多彩色系矩阵
const categoryColors = [
  { bg: '#e3f2fd', color: '#1976d2' },
  { bg: '#e8f5e9', color: '#388e3c' },
  { bg: '#fff3e0', color: '#f57c00' },
  { bg: '#ffebee', color: '#d32f2f' },
  { bg: '#f3e5f5', color: '#7b1fa2' },
  { bg: '#e0f7fa', color: '#00838f' }
]

const hasAnyTabContent = computed(() => {
  return (
    parsedIngredients.value.length > 0 ||
    !!props.product.origins ||
    parsedCategories.value.length > 0 ||
    !!cleanCountries.value
  )
})
</script>

<style scoped lang="less">
.cute-detail-container {
  display: flex;
  flex-direction: column;
  gap: 16px;
  padding: 16px;
  box-sizing: border-box;

  .card {
    background: #ffffff;
    border-radius: 20px;
    box-shadow: 0 8px 24px rgba(255, 154, 158, 0.12);
    padding: 18px;
    box-sizing: border-box;
    border: 1px solid rgba(255, 228, 230, 0.6);
  }

  .core-card {
    .card-tip {
      font-size: 12px;
      color: #e66767;
      background: #fff5f5;
      padding: 8px 12px;
      border-radius: 10px;
      line-height: 1.5;
      margin-bottom: 16px;
    }

    .core-content {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 16px;

      .img-wrapper {
        flex-shrink: 0;
        width: 120px;
        height: 120px;
        border-radius: 16px;
        overflow: hidden;
        background: #fff0f3;
        display: flex;
        align-items: center;
        justify-content: center;
        padding: 6px;
        border: 2px dashed #ffb3c1;

        img {
          width: 100%;
          height: 100%;
          object-fit: contain;
          border-radius: 10px;
        }
      }

      .info-wrapper {
        flex: 1;
        display: flex;
        flex-direction: column;
        gap: 6px;
        min-width: 0;

        .brand-badge {
          display: inline-block;
          font-size: 13px;
          font-weight: 600;
          color: #d63031;
          background: #ffeaa7;
          padding: 2px 8px;
          border-radius: 6px;
          width: fit-content;
        }

        .product-name-zh {
          font-size: 16px;
          font-weight: 700;
          color: #2d3436;
          overflow: hidden;
          text-overflow: ellipsis;
          white-space: nowrap;
        }

        .product-name-en {
          font-size: 12px;
          color: #636e72;
          overflow: hidden;
          text-overflow: ellipsis;
          white-space: nowrap;
        }

        .barcode-text {
          font-size: 11px;
          color: #b2bec3;
          font-family: monospace;

          span {
            color: #636e72;
            font-weight: 500;
          }
        }

        .meta-row {
          display: flex;
          gap: 6px;
          flex-wrap: wrap;

          .meta-tag {
            font-size: 11px;
            background: #f1f2f6;
            color: #57606f;
            padding: 2px 6px;
            border-radius: 4px;
          }
        }

        .nova-tag-wrapper {
          margin-top: 4px;

          .nova-badge {
            display: inline-block;
            font-size: 11px;
            font-weight: 600;
            padding: 3px 8px;
            border-radius: 6px;
          }
        }
      }
    }
  }

  .tab-card {
    padding: 0;
    overflow: hidden;

    :deep(.van-tabs__nav) {
      background: transparent;
      padding-top: 6px;
    }

    :deep(.van-tab) {
      font-weight: 600;
      color: #636e72;
    }

    .tab-content-padded {
      padding: 16px;

      &.plain-card-box {
        background: #fafafa;
        border-radius: 12px;
        margin: 12px;
        padding: 14px;
      }

      .cute-text-content {
        font-size: 14px;
        color: #2d3436;
        line-height: 1.6;
        font-weight: 500;
      }

      .ingredient-item {
        position: relative;
        padding: 10px 14px;
        margin-bottom: 8px;
        border-radius: 10px;
        background: #fff9fa;
        border: 1px solid #ffe3e6;
        overflow: hidden;
        display: flex;
        justify-content: space-between;
        align-items: center;

        .progress-bg {
          position: absolute;
          left: 0;
          top: 0;
          bottom: 0;
          background: rgba(255, 107, 129, 0.12);
          z-index: 1;
        }

        .ingredient-text {
          position: relative;
          z-index: 2;
          font-size: 13px;
          color: #2d3436;
          flex: 1;
          padding-right: 12px;
          word-break: break-all;
          font-weight: 500;
        }

        .ingredient-percent {
          position: relative;
          z-index: 2;
          font-size: 13px;
          font-weight: 700;
          color: #ff6b81;
          flex-shrink: 0;
        }
      }

      .tags-matrix {
        display: flex;
        flex-wrap: wrap;
        gap: 8px;

        .category-tag {
          font-size: 12px;
          font-weight: 600;
          padding: 6px 12px;
          border-radius: 10px;
        }
      }
    }
  }

  .footer-action {
    margin-top: 6px;
    margin-bottom: 10px;

    .re-scan-btn {
      font-size: 16px;
      font-weight: 600;
      letter-spacing: 0.5px;
      box-shadow: 0 4px 15px rgba(255, 154, 158, 0.4);
      border: none;
    }
  }
}
</style>