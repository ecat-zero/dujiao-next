<template>
  <!-- 列表模式：浅色圆角商品行，缩略图、名称标签、价格与圆形购买入口 -->
  <article
    v-if="row"
    class="prow group relative flex min-w-0 cursor-pointer items-center gap-3 rounded-2xl border border-slate-200/80 bg-white px-3 py-2.5 shadow-sm transition-all hover:border-sky-200 hover:shadow-md md:gap-4 md:px-4"
    :class="[soldOut && 'opacity-55']"
    :style="{ '--h': hue }"
    role="link"
    tabindex="0"
    @click="$emit('click', product.slug)"
    @keydown.enter="$emit('click', product.slug)"
  >
    <div class="relative grid h-14 w-14 shrink-0 place-items-center overflow-hidden rounded-xl bg-slate-100 md:h-[60px] md:w-[60px]" :class="soldOut && 'grayscale'">
      <template v-if="hasImage">
        <img :src="displayImageSrc" alt="" aria-hidden="true" loading="lazy" decoding="async" class="absolute inset-0 h-full w-full scale-150 object-cover opacity-50 blur-lg" />
        <img :src="displayImageSrc" :alt="title" loading="lazy" decoding="async" class="relative h-full w-full rounded-xl object-cover" @error="handleImageError" />
      </template>
      <span v-else aria-hidden="true" class="text-xl font-extrabold text-slate-500">{{ monogram }}</span>
    </div>

    <div class="min-w-0 flex-1">
      <h3 class="truncate text-sm font-semibold leading-snug text-slate-800 md:text-[15px]">{{ title }}</h3>
      <div class="mt-1.5 flex min-w-0 flex-wrap items-center gap-1.5">
        <span class="inline-flex items-center rounded-full border border-sky-200 bg-sky-50 px-2 py-0.5 text-[10px] font-medium leading-4 text-sky-700">{{ product.fulfillment_type === 'auto' ? '自动交付' : '人工交付' }}</span>
        <span class="inline-flex items-center rounded-full border border-sky-200 bg-white px-2 py-0.5 text-[10px] font-medium leading-4 text-sky-700">{{ soldOut ? t('products.stockStatus.outOfStock') : '有库存' }}</span>
      </div>
    </div>

    <div class="flex shrink-0 items-center gap-2 md:gap-3">
      <div class="flex flex-col items-end tabular-nums">
        <span v-if="price.discounted" class="theme-price-original text-[10px] leading-tight">{{ formatPrice(product.price_amount, siteCurrency) }}</span>
        <span class="whitespace-nowrap text-sm font-bold leading-tight text-slate-800 md:text-base" :class="price.class">{{ formatPrice(price.amount, siteCurrency) }}</span>
      </div>
      <button
        type="button"
        class="prow-buy inline-flex h-9 w-9 shrink-0 items-center justify-center rounded-full border border-sky-200 bg-white text-sky-700 transition-colors hover:border-sky-400 hover:bg-sky-50 disabled:pointer-events-none disabled:opacity-40 md:h-10 md:w-10"
        :aria-label="t('products.quickBuyAria')"
        :disabled="soldOut"
        @click.stop="$emit('quickBuy', product)"
        @keydown.enter.stop
      >
        <ShoppingCart class="h-4 w-4" />
      </button>
    </div>
  </article>

  <!-- 无边框卡片：浅色托盘上浮着一块封面。lead 为分类首位的大卡 -->
  <article
    v-else
    class="pcard group relative flex h-full min-w-0 cursor-pointer flex-col rounded-2xl border border-border/70 bg-card dark:border-[#343943] dark:bg-[#1c1f26] p-2.5 text-card-foreground shadow-sm focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-primary"
    :class="[soldOut && 'opacity-60']"
    :style="{ '--h': hue }"
    role="link"
    tabindex="0"
    @click="$emit('click', product.slug)"
    @keydown.enter="$emit('click', product.slug)"
  >
    <div
      class="relative grid shrink-0 place-items-center overflow-hidden rounded-2xl"
      :class="[
        'aspect-[16/10] w-full',
        hasImage ? 'bg-muted' : 'bg-[hsl(var(--h)_62%_94%)] dark:bg-[hsl(var(--h)_32%_17%)]',
        soldOut && 'grayscale',
      ]"
    >
      <template v-if="hasImage">
        <!-- 同一张图放大模糊，给托盘染上商品自己的色调 -->
        <img :src="displayImageSrc" alt="" aria-hidden="true" loading="lazy" decoding="async"
          class="absolute inset-0 h-full w-full scale-150 object-cover opacity-50 blur-2xl saturate-150" />
        <!-- 绝对定位：不让图片的原始尺寸撑高卡片 -->
        <div class="absolute inset-0 flex items-center justify-center">
          <img :src="displayImageSrc" :alt="title" loading="lazy" decoding="async"
            class="pcard-tile h-[62%] w-auto max-w-[80%] rounded-xl object-cover"
            @error="handleImageError" />
        </div>
      </template>
      <span v-else role="img" :aria-label="title"
        class="font-extrabold tracking-tighter text-[hsl(var(--h)_55%_38%)] dark:text-[hsl(var(--h)_55%_76%)]"
        :class="lead ? 'text-6xl md:text-8xl' : 'text-[44px]'">
        {{ monogram }}
      </span>

      <span v-if="flag" class="pcard-flag absolute left-2 top-2" :class="flag.class">{{ flag.label }}</span>
    </div>

    <div class="flex min-w-0 flex-1 flex-col px-1 pb-1 pt-3">
      <h3 class="line-clamp-2 text-[15px] font-bold leading-snug">
        {{ title }}
      </h3>
      <p v-if="description" class="pcard-description mt-1 line-clamp-2 text-xs leading-relaxed text-muted-foreground">
        {{ description }}
      </p>
      <div class="mt-auto flex min-w-0 items-center justify-between gap-2 pt-3 tabular-nums">
        <span class="flex min-w-0 items-baseline gap-1 whitespace-nowrap" :class="price.class" :aria-label="price.aria">
          <b class="text-[18px] font-bold leading-tight tracking-tight">{{ formatPrice(price.amount, '') }}</b>
          <span v-if="siteCurrency" class="text-[11px] font-semibold text-muted-foreground">{{ siteCurrency }}</span>
        </span>
        <span class="shrink-0 text-xs" :class="stock.text">{{ getGlassStockStatusLabel(product) }}</span>
      </div>
      <button
        type="button"
        class="pcard-cart mt-3 inline-flex h-9 w-full shrink-0 items-center justify-center gap-2 rounded-xl bg-secondary px-3 text-sm font-semibold text-foreground transition-colors hover:bg-foreground hover:text-background disabled:pointer-events-none disabled:opacity-50"
        :aria-label="t('products.quickBuyAria')"
        :disabled="soldOut"
        @click.stop="$emit('quickBuy', product)"
        @keydown.enter.stop
      >
        <ShoppingCart class="h-4 w-4" />
        <span>{{ soldOut ? t('quickBuy.soldOut') : t('products.quickBuy') }}</span>
      </button>
    </div>
  </article>
</template>

<script lang="ts">
/** 列表模式的列：商品 | 交付方式 | 库存 | 价格 | 购买。表头和每一行共用，才能对齐 */
export const rowColsClass = 'md:grid md:grid-cols-[minmax(0,1fr)_6.5rem_8.5rem_8rem_5.25rem]'
</script>

<script setup lang="ts">
import { useI18n } from 'vue-i18n'
import { computed, ref, watch } from 'vue'
import { ShoppingCart } from 'lucide-vue-next'
import { getFirstImageUrl, getImageUrl, placeholderHue } from '@/utils/image'
import { useLocalized, useProductLabels } from '@/composables/useProduct'

const props = withDefaults(defineProps<{
  product: any
  maxTags?: number
  /** 分类首位的大卡：占 2 列 2 行，带描述和购买按钮 */
  lead?: boolean
  /** 列表模式的表格行，需放在使用 rowColsClass 表头的容器里 */
  row?: boolean
}>(), {
  maxTags: 2,
  lead: false,
  row: false,
})

defineEmits<{
  click: [slug: string]
  quickBuy: [product: any]
}>()

const { t } = useI18n()
const { getLocalizedText, siteCurrency, formatPrice } = useLocalized()
const { getStockStatusLabel, isSoldOut, hasPromotionPrice, getPromotionPriceAmount, hasPromotionRules, hasWholesalePrices, getCardExclusivePrice } = useProductLabels()

// Glass 模板库存文案：可显示精确库存时使用简洁的“库存 N”格式
const getGlassStockStatusLabel = (product: any) => {
  if (product?.stock_status === 'low_stock') {
    const quantityHidden = product?.stock_quantity_hidden === true || String(product?.stock_display_mode || '').trim() !== 'exact'
    if (!quantityHidden) {
      const count = Number(product?.fulfillment_type === 'manual' ? product?.manual_stock_available : product?.auto_stock_available)
      if (Number.isFinite(count) && count > 0) return t('products.stockStatus.exactCount', { count })
    }
  }
  return getStockStatusLabel(product)
}
const exclusivePrice = computed(() => getCardExclusivePrice(props.product))

const title = computed(() => getLocalizedText(props.product.title))
const soldOut = computed(() => isSoldOut(props.product))
const description = computed(() => getLocalizedText(props.product.description))

const price = computed(() => {
  const p = props.product
  if (exclusivePrice.value !== null) {
    return { amount: exclusivePrice.value, discounted: true, class: 'text-amber-600 dark:text-amber-300', aria: undefined }
  }
  if (hasPromotionPrice(p)) {
    const amount = getPromotionPriceAmount(p)
    return { amount, discounted: true, class: 'theme-price-promotion', aria: t('products.promotionPriceAria', { price: formatPrice(amount, siteCurrency.value) }) }
  }
  return { amount: p.price_amount, discounted: false, class: soldOut.value ? 'text-[var(--muted)]' : 'text-[var(--text)]', aria: t('products.priceAria', { price: formatPrice(p.price_amount, siteCurrency.value) }) }
})

// 封面左上角只放一个最重要的优惠标记
const deal = computed(() => {
  const p = props.product
  if (exclusivePrice.value !== null) return { label: t('products.memberPriceTag'), class: 'bg-amber-400 text-black' }
  if (hasPromotionPrice(p)) return { label: t('products.promotionTag'), class: 'bg-danger text-white' }
  if (hasWholesalePrices(p)) return { label: t('products.wholesaleTag'), class: 'bg-success text-white dark:bg-emerald-950 dark:text-emerald-200' }
  if (hasPromotionRules(p)) return { label: t('products.promotionBadge'), class: 'bg-warm text-white dark:bg-amber-900 dark:text-amber-200' }
  return null
})

const flag = computed(() => soldOut.value
  ? { label: t('products.stockStatus.outOfStock'), class: 'bg-foreground text-background' }
  : deal.value)

const stock = computed(() => ({
  low_stock: { text: 'font-medium text-warning', dot: 'bg-warning' },
  out_of_stock: { text: 'text-muted-foreground', dot: 'bg-muted-foreground/50' },
} as Record<string, { text: string; dot: string }>)[props.product?.stock_status] ?? { text: 'text-muted-foreground', dot: 'bg-success' })

// 无图时用标题首字，托盘和字的色相由商品 id 派生
const monogram = computed(() => Array.from(title.value.trim())[0] ?? '')
const hue = computed(() => placeholderHue(props.product?.id))

const imageErrored = ref(false)
const attemptIdx = ref(0)

const imageCandidates = computed<string[]>(() => {
  const arr: string[] = []
  const primary = getFirstImageUrl(props.product?.images)
  if (primary) arr.push(primary)
  const categoryIcon = props.product?.category?.icon
  if (categoryIcon) {
    const resolved = getImageUrl(categoryIcon)
    if (resolved && resolved !== primary) arr.push(resolved)
  }
  return arr
})

const displayImageSrc = computed(() => imageCandidates.value[attemptIdx.value] ?? '')
const hasImage = computed(() => Boolean(displayImageSrc.value) && !imageErrored.value)

watch(imageCandidates, () => {
  attemptIdx.value = 0
  imageErrored.value = false
}, { deep: true })

const handleImageError = () => {
  if (attemptIdx.value < imageCandidates.value.length - 1) {
    attemptIdx.value++
  } else {
    imageErrored.value = true
  }
}
</script>

<style scoped>
.pcard {
  transition: transform 250ms var(--ui-ease-out), box-shadow 250ms;
}

/* Glass 使用 data-theme 管理主题，不依赖全局 .dark class。 */
:global(.glass-layout[data-theme='dark']) .pcard,
:global(.glass-layout[data-theme='dark']) .prow {
  border-color: #343943;
  background-color: #1c1f26;
  color: #f3f4f6;
}

/* 列表卡片深色模式保留层次，同时确保商品标题与价格清晰可读。 */
:global(.glass-layout[data-theme='dark']) .prow h3,
:global(.glass-layout[data-theme='dark']) .prow .prow-price {
  color: #f3f4f6;
}

/* 深色模式下，卡片和列表模式的购买按钮统一使用黑底白字。 */
:global(.glass-layout[data-theme='dark']) .pcard-cart,
:global(.glass-layout[data-theme='dark']) .prow-buy {
  border: 1px solid #343943 !important;
  background-color: #090a0d !important;
  color: #fff !important;
}
:global(.glass-layout[data-theme='dark']) .pcard-cart:hover:not(:disabled),
:global(.glass-layout[data-theme='dark']) .prow-buy:hover:not(:disabled) {
  background-color: #000 !important;
  color: #fff !important;
}

/* The generic card hover animation also sets button colors; keep the dark
   purchase action black with white icon and label in every hover state. */
:global(.glass-layout[data-theme='dark']) .pcard:hover .pcard-cart:not(:disabled),
:global(.glass-layout[data-theme='dark']) .pcard .pcard-cart:hover:not(:disabled),
:global(.glass-layout[data-theme='dark']) .pcard .pcard-cart:focus-visible {
  border-color: #4b5563 !important;
  background: #090a0d !important;
  color: #fff !important;
}
:global(.glass-layout[data-theme='dark']) .pcard .pcard-cart :deep(svg),
:global(.glass-layout[data-theme='dark']) .pcard .pcard-cart :deep(span) {
  color: #fff !important;
}

.pcard-tile {
  box-shadow: 0 10px 20px -10px rgba(0, 0, 0, 0.4);
  transition: transform 350ms var(--ui-ease-out);
}

@media (hover: hover) {
  .pcard:hover {
    transform: translateY(-3px);
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05), 0 24px 44px -18px rgba(0, 0, 0, 0.26);
  }
  .dark .pcard:hover {
    box-shadow: 0 0 0 1px rgba(255, 255, 255, 0.16), 0 24px 44px -18px rgba(0, 0, 0, 0.8);
  }
  .pcard:hover .pcard-tile {
    transform: scale(1.06) rotate(-2deg);
  }
  .pcard:hover .pcard-cart:not(:disabled) {
    background: var(--ui-text-primary);
    color: var(--ui-bg-page);
  }
}

.prow {
  transition: background-color 200ms, box-shadow 200ms, transform 200ms var(--ui-ease-out);
}
@media (hover: hover) {
  .prow:hover {
    background: var(--color-card);
    transform: translateY(-1px);
    box-shadow: 0 1px 2px rgba(0, 0, 0, 0.05), 0 14px 28px -16px rgba(0, 0, 0, 0.22);
  }
  .dark .prow:hover {
    background: var(--color-secondary);
    box-shadow: 0 0 0 1px rgba(255, 255, 255, 0.12);
  }
}
.prow-buy {
  transition: transform 200ms var(--ui-ease-out);
}
@media (hover: hover) {
  .prow:hover .prow-buy:not(:disabled) {
    transform: scale(1.06);
  }
  .prow:hover .pcard-tile {
    transform: scale(1.1) rotate(-3deg);
  }
}

.pcard-flag {
  border-radius: 999px;
  padding: 0 0.5rem;
  font-size: 11px;
  font-weight: 700;
  line-height: 22px;
}

@media (prefers-reduced-motion: reduce) {
  .pcard,
  .pcard-tile {
    transition: none;
  }
}
</style>
