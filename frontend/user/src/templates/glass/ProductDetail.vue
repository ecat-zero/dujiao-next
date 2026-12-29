<template>
  <div class="product-detail-page min-h-screen bg-background pb-16 pt-6 text-foreground md:pt-8">
    <div class="container mx-auto px-4">
      <!-- Loading Skeleton -->
      <div v-if="loading" class="space-y-6" aria-hidden="true">
        <div class="h-5 w-48 rounded theme-skeleton"></div>
        <div class="grid gap-5 lg:grid-cols-12 lg:gap-6">
          <div class="aspect-[4/3] rounded-[28px] theme-skeleton lg:col-span-7"></div>
          <div class="theme-float space-y-5 rounded-[28px] bg-card p-6 md:p-8 lg:col-span-5">
            <div class="h-3 w-24 rounded theme-skeleton"></div>
            <div class="h-8 w-3/4 rounded theme-skeleton"></div>
            <div class="h-4 w-full rounded theme-skeleton"></div>
            <div class="h-10 w-40 rounded theme-skeleton"></div>
            <div class="h-12 w-full rounded-full theme-skeleton"></div>
          </div>
        </div>
      </div>

      <!-- Product Content -->
      <div v-else-if="product">
        <BreadcrumbNav
          class="mb-5"
          :items="[
            { label: t('nav.home'), to: '/' },
            { label: t('nav.products'), to: '/products' },
            { label: getLocalizedText(product.title) },
          ]"
        />

        <!-- 大屏：左列图片 + 详情，右列购买面板跟随滚动；小屏按 图片 → 购买 → 详情 顺序堆叠 -->
        <div class="grid gap-5 lg:grid-cols-12 lg:gap-6">
          <ProductStage
            class="lg:col-span-7"
            :images="images"
            :current-image="currentImage"
            :product-title="getLocalizedText(product.title)"
            :product-id="product.id"
            @update:current-image="currentImage = $event"
          />

          <div class="glass-product-panel buy-panel theme-float rounded-[22px] bg-card p-5 md:rounded-[28px] md:p-8 lg:sticky lg:top-24 lg:col-span-5 lg:row-span-2 lg:self-start lg:overflow-y-auto">
            <div v-if="categoryName" class="mb-2 line-clamp-1 text-[13px] text-muted-foreground">{{ categoryName }}</div>

            <h1 class="text-balance text-2xl font-bold leading-snug tracking-tight md:text-[28px]">
              {{ getLocalizedText(product.title) }}
            </h1>

            <p v-if="getLocalizedText(product.description)" class="mt-3 text-[15px] leading-relaxed text-muted-foreground">
              {{ getLocalizedText(product.description) }}
            </p>

            <div class="mt-4 flex flex-wrap items-center gap-1.5">
              <Badge :variant="product.purchase_type === 'guest' ? 'warning' : 'success'">
                <UserPlus v-if="product.purchase_type === 'guest'" class="h-3 w-3" />
                <Lock v-else class="h-3 w-3" />
                {{ getPurchaseTypeLabel(product.purchase_type) }}
              </Badge>
              <Badge :variant="product.fulfillment_type === 'auto' ? 'info' : 'neutral'">
                <Zap v-if="product.fulfillment_type === 'auto'" class="h-3 w-3" />
                <Clock v-else class="h-3 w-3" aria-hidden="true" />
                {{ getFulfillmentTypeLabel(product.fulfillment_type) }}
              </Badge>
              <Badge :variant="getStockBadgeVariant(product.stock_status)">
                {{ getStockStatusLabel(product) }}
              </Badge>
              <Badge v-for="(tag, index) in product.tags || []" :key="index" variant="neutral">{{ tag }}</Badge>
            </div>

            <!-- 价格：数字大、币种小；有优惠时原价划线跟在后面，下面一行说明省了多少 -->
            <div class="mt-6" :class="price.tone">
              <div class="flex flex-wrap items-baseline gap-x-3 gap-y-1">
                <span class="text-[40px] font-bold leading-none tracking-tight tabular-nums" :class="!price.tone && 'text-foreground'">
                  {{ formatPrice(price.final, '') }}<span class="ml-1.5 text-sm font-medium text-muted-foreground">{{ siteCurrency }}</span>
                </span>
                <span v-if="price.original" class="theme-price-original">{{ formatPrice(price.original, siteCurrency) }}</span>
                <Badge v-if="(selectedSku && hasSkuPromotionPrice(selectedSku)) || (!selectedSku && hasPromotionPrice(product))" variant="danger">
                  {{ t('products.promotionTag') }}
                </Badge>
                <Badge v-if="showSelectedSkuMemberBadge" variant="warning">{{ t('products.memberPriceTag') }}</Badge>
                <Badge v-if="hasSelectedSkuWholesalePrice" variant="success">{{ t('products.wholesaleTag') }}</Badge>
              </div>
              <p v-if="price.note" class="mt-2 text-sm font-medium">{{ price.note }}</p>
            </div>

            <!-- 批发价规则展示 -->
            <div v-if="selectedSkuWholesaleRules.length" class="mt-5 rounded-2xl border border-emerald-200 bg-emerald-50/50 px-4 py-3 dark:border-emerald-800/50 dark:bg-emerald-950/20">
              <h2 class="mb-2 flex items-center gap-1.5 text-sm font-bold text-emerald-700 dark:text-emerald-300">
                {{ t('products.wholesaleRulesTitle') }}
              </h2>
              <div class="flex flex-wrap gap-2">
                <Badge v-for="tier in selectedSkuWholesaleRules" :key="`${tier.sku_id || tier.sku_code || 'all'}-${tier.min_quantity}`" variant="success" class="rounded-full px-3 py-1 font-medium">
                  {{ formatWholesaleTier(tier) }}
                </Badge>
              </div>
            </div>

            <!-- 活动规则展示 -->
            <div v-if="hasPromotionRules(product)" class="mt-5 rounded-2xl border border-orange-200 dark:border-orange-800/50 bg-orange-50/50 dark:bg-orange-950/20 px-4 py-3">
              <h2 class="mb-2 text-sm font-bold text-orange-700 dark:text-orange-300 flex items-center gap-1.5">
                <Tag class="w-4 h-4" />
                {{ t('products.promotionRulesTitle') }}
              </h2>
              <ul class="space-y-1">
                <li v-for="rule in getPromotionRules(product)" :key="rule.id" class="text-sm text-orange-600 dark:text-orange-300/90 flex items-center gap-1.5">
                  <span class="w-1 h-1 rounded-full bg-orange-400 dark:bg-orange-500 shrink-0"></span>
                  <span>{{ formatPromotionRule(rule) }}</span>
                </li>
              </ul>
            </div>


            <div v-if="activeSkus.length" class="mt-6">
              <h2 class="mb-2.5 text-[13px] font-semibold text-muted-foreground">{{ t('productDetail.skuTitle') }}</h2>
              <div class="grid grid-cols-2 gap-2">
                <button
                  v-for="sku in activeSkus"
                  :key="sku.id"
                  type="button"
                  class="flex min-h-[44px] flex-col items-start rounded-2xl border-2 px-3 py-2 text-left text-sm transition-colors focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-primary"
                  :class="[
                    normalizeSkuId(sku.id) === selectedSkuId ? 'border-foreground bg-card' : 'border-transparent bg-secondary',
                    isSkuPurchasable(sku) ? 'hover:border-foreground/40' : 'cursor-not-allowed opacity-50',
                  ]"
                  :disabled="!isSkuPurchasable(sku)"
                  :aria-pressed="normalizeSkuId(sku.id) === selectedSkuId"
                  @click="selectedSkuId = normalizeSkuId(sku.id)"
                >
                  <span class="font-semibold leading-tight">{{ skuDisplayText(sku) }}</span>
                  <span class="mt-1 rounded-full border px-2 py-0.5 text-[11px]" :class="skuStockBadgeClass(sku)">
                    {{ skuStockText(sku) }}
                  </span>
                </button>
              </div>
              <p v-if="requiresSKUSelection" class="mt-2 text-xs text-amber-500">{{ t('productDetail.skuRequired') }}</p>
            </div>

            <div class="mt-6 flex items-center justify-between gap-4">
              <h2 class="text-[13px] font-semibold text-muted-foreground">{{ t('productDetail.quantity') }}</h2>
              <div class="flex items-center rounded-full bg-secondary p-1">
                <button
                  type="button"
                  class="flex h-9 w-9 items-center justify-center rounded-full text-foreground transition-colors hover:bg-card disabled:opacity-30"
                  :disabled="quantity <= quantityEffectiveMin"
                  @click="quantity = Math.max(quantityEffectiveMin, quantity - 1)"
                >
                  <Minus class="h-4 w-4" :stroke-width="2.5" />
                </button>
                <input
                  type="text"
                  inputmode="numeric"
                  class="h-9 w-12 bg-transparent text-center text-sm font-semibold tabular-nums text-foreground outline-none"
                  :aria-label="t('productDetail.quantity')"
                  :value="quantity"
                  @change="handleQuantityInput($event)"
                  @keydown.enter.prevent="($event.target as HTMLInputElement)?.blur()"
                />
                <button
                  type="button"
                  class="flex h-9 w-9 items-center justify-center rounded-full text-foreground transition-colors hover:bg-card disabled:opacity-30"
                  :disabled="quantityEffectiveLimit !== null && quantity >= quantityEffectiveLimit"
                  @click="quantity = quantity + 1"
                >
                  <Plus class="h-4 w-4" :stroke-width="2.5" />
                </button>
              </div>
            </div>

            <!-- 购买按钮保留在商品详情内容中，不启用底部固定购买栏 -->
            <div class="mt-6 space-y-3">
              <Alert v-if="cannotPurchaseReason" variant="destructive">
                <AlertDescription class="font-semibold">{{ cannotPurchaseReason }}</AlertDescription>
              </Alert>
              <Alert v-if="purchaseWarning" class="border-warning/40 text-warning">
                <AlertDescription class="font-semibold text-warning">{{ purchaseWarning }}</AlertDescription>
              </Alert>

              <Button v-if="requiresLogin" :class="[inkButton, 'w-full']" @click="goLogin">
                {{ t('productDetail.loginToBuy') }}
              </Button>
              <div v-else class="grid grid-cols-2 gap-3">
                <Button variant="secondary" class="h-12 rounded-full font-semibold" :disabled="!canPurchase" @click="addToCart">
                  <ShoppingCart />
                  {{ t('productDetail.addToCart') }}
                </Button>
                <Button :class="inkButton" :disabled="!canPurchase" @click="buyNow">
                  {{ t('productDetail.buyNow') }}
                </Button>
              </div>
              <div v-if="canShareAffiliateLink" class="space-y-1">
                <Button variant="ghost" class="w-full" @click="copyAffiliateLink">
                  <Link2 class="h-4 w-4" /> {{ t('productDetail.copyAffiliateLink') }}
                </Button>
                <p v-if="affiliateRateHint" class="text-center text-xs text-muted-foreground">{{ affiliateRateHint }}</p>
              </div>
            </div>
          </div>

          <div v-if="product.content || relatedPosts.length" class="min-w-0 space-y-5 lg:col-span-7 lg:space-y-6">
            <section v-if="product.content" class="glass-product-panel theme-float rounded-[22px] bg-card p-5 md:rounded-[28px] md:p-8">
              <h2 class="mb-5 text-[19px] font-bold tracking-tight md:text-[22px]">{{ t('productDetail.details') }}</h2>
              <div
                v-html="processHtmlForDisplay(getLocalizedText(product.content))"
                class="prose prose-gray max-w-none theme-prose dark:prose-invert"
              ></div>
            </section>

            <section v-if="relatedPosts.length">
              <h2 class="mb-4 text-[19px] font-bold tracking-tight md:text-[22px]">{{ t('productDetail.relatedPosts') }}</h2>
              <div class="grid grid-cols-1 gap-4 sm:grid-cols-2">
                <router-link
                  v-for="rp in relatedPosts"
                  :key="rp.id"
                  :to="`/blog/${rp.slug}`"
                  class="theme-float group flex flex-col overflow-hidden rounded-[22px] bg-card p-1.5"
                >
                  <div v-if="rp.thumbnail" class="h-32 overflow-hidden rounded-2xl">
                    <img :src="getImageUrl(rp.thumbnail)" :alt="getLocalizedText(rp.title)" loading="lazy" class="h-full w-full object-cover transition-transform duration-300 group-hover:scale-105" />
                  </div>
                  <div class="flex flex-1 flex-col p-3.5">
                    <h3 class="mb-2 line-clamp-2 font-semibold">{{ getLocalizedText(rp.title) }}</h3>
                    <p v-if="rp.summary" class="mb-3 line-clamp-2 text-sm leading-relaxed text-muted-foreground">
                      {{ getLocalizedText(rp.summary) }}
                    </p>
                    <time class="mt-auto text-xs text-muted-foreground">{{ formatRelatedPostDate(rp.published_at) }}</time>
                  </div>
                </router-link>
              </div>
            </section>
          </div>
        </div>

        <div class="mt-8">
          <router-link :to="backToListTo" class="theme-pill-link gap-1 pl-2.5 pr-3.5">
            <ArrowLeft class="h-3.5 w-3.5" aria-hidden="true" />
            {{ t('productDetail.backToProducts') }}
          </router-link>
        </div>

      </div>

      <!-- Error State -->
      <EmptyState
        v-else
        size="lg"
        icon="alert"
        :title="t('productDetail.notFound')"
      >
        <template #action>
          <Button class="rounded-full h-10" @click="loadProduct">
            <RotateCw />
            {{ t('errorBoundary.retry') }}
          </Button>
          <Button variant="secondary" as-child class="rounded-full h-10">
            <router-link :to="backToListTo">{{ t('productDetail.backToProducts') }}</router-link>
          </Button>
        </template>
      </EmptyState>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import { useI18n } from 'vue-i18n'
import { ArrowLeft, Clock, Link2, Lock, Minus, Plus, RotateCw, ShoppingCart, Tag, UserPlus, Zap } from 'lucide-vue-next'
import { getImageUrl } from '@/utils/image'
import { processHtmlForDisplay } from '@/utils/content'
import { useProductDetail } from '@/composables/useProductDetail'
import ProductStage from '@/components/product/ProductStage.vue'
import { resolveDetailPrice } from '@/utils/detailPrice'
import BreadcrumbNav from '@/components/BreadcrumbNav.vue'
import EmptyState from '@/components/EmptyState.vue'
import { Alert, AlertDescription } from '@/components/ui/alert'
import { Badge } from '@/components/ui/badge'
import { Button } from '@/components/ui/button'

const { t } = useI18n()

// 全部业务逻辑由 useProductDetail 提供（与 vault 模板共用，保证功能一致）
const {
  getLocalizedText, siteCurrency, formatPrice,
  getPurchaseTypeLabel, getFulfillmentTypeLabel, getStockBadgeVariant, getStockStatusLabel,
  hasPromotionPrice, getPromotionPriceAmount, getPromotionSaveAmount,
  hasSkuPromotionPrice, getSkuPromotionSaveAmount,
  hasPromotionRules, getPromotionRules,
  formatPromotionRule, formatWholesaleTier, formatRelatedPostDate, normalizeSkuId,
  loading, product, relatedPosts, currentImage, selectedSkuId, quantity, purchaseWarning,
  activeSkus, selectedSku,
  selectedSkuMemberPrice, hasMemberPrice,
  hasSelectedSkuWholesalePrice, selectedSkuWholesaleFinalIsMember, selectedSkuWholesaleFinalPrice,
  selectedSkuWholesaleRules,
  selectedSkuPromotionPrice, selectedSkuPromotionFinalIsMember, selectedSkuPromotionFinalPrice,
  showSelectedSkuMemberBadge,
  isSkuPurchasable, skuDisplayText, skuStockText, skuStockBadgeClass,
  quantityEffectiveLimit, quantityEffectiveMin, handleQuantityInput,
  requiresLogin, requiresSKUSelection, canPurchase, cannotPurchaseReason,
  categoryName, images,
  backToListTo,
  addToCart, buyNow, goLogin, loadProduct,
  canShareAffiliateLink, copyAffiliateLink, affiliateRateHint,
} = useProductDetail()

// 主操作用墨色，与首页一致；蓝色只留给链接
const inkButton = 'h-12 rounded-full bg-foreground font-semibold text-background hover:bg-foreground/85'

const TONE = {
  member: 'text-amber-600 dark:text-amber-300',
  wholesale: 'text-emerald-600 dark:text-emerald-300',
  promotion: 'text-rose-600 dark:text-rose-300',
}

// 当前要展示的价格：成交价、划线原价、优惠说明、强调色。取舍规则见 resolveDetailPrice
const price = computed(() => {
  const sku = selectedSku.value
  const item = product.value
  const resolved = resolveDetailPrice({
    skuPrice: sku?.price_amount,
    wholesale: sku && hasSelectedSkuWholesalePrice.value
      ? { final: selectedSkuWholesaleFinalPrice.value, isMember: selectedSkuWholesaleFinalIsMember.value }
      : undefined,
    skuPromotion: sku && hasSkuPromotionPrice(sku)
      ? {
          price: selectedSkuPromotionPrice.value,
          save: getSkuPromotionSaveAmount(sku),
          memberFinal: selectedSkuPromotionFinalIsMember.value ? selectedSkuPromotionFinalPrice.value : undefined,
        }
      : undefined,
    memberPrice: hasMemberPrice.value ? selectedSkuMemberPrice.value : undefined,
    productPrice: item?.price_amount,
    productPromotion: hasPromotionPrice(item)
      ? { price: getPromotionPriceAmount(item), save: getPromotionSaveAmount(item) }
      : undefined,
  })
  const saved = `${t('products.saveAmount')} ${formatPrice(resolved.saved, siteCurrency.value)}`
  const tag = { member: t('products.memberPriceTag'), wholesale: t('products.wholesaleTag') }[resolved.kind as 'member' | 'wholesale']
  return {
    final: resolved.final,
    original: resolved.original,
    tone: resolved.kind ? TONE[resolved.kind as keyof typeof TONE] : '',
    note: resolved.kind ? (tag ? `${tag} · ${saved}` : saved) : '',
  }
})


</script>

<style scoped>
/* 购买面板跟随滚动时不超过视口，规格很多时在面板内滚动 */
@media (min-width: 1024px) {
  .buy-panel {
    max-height: calc(100vh - 7.5rem);
  }
}

.glass-product-panel {
  border: 1px solid rgba(127,127,127,.14);
  background: rgba(255,255,255,.78);
  backdrop-filter: blur(18px) saturate(145%);
  -webkit-backdrop-filter: blur(18px) saturate(145%);
  box-shadow: 0 12px 36px rgba(15,23,42,.055), inset 0 1px 0 rgba(255,255,255,.72);
}
.glass-layout[data-theme='dark'] .product-detail-page {
  color: var(--text);
  background: var(--page-bg);
}
.glass-layout[data-theme='dark'] .glass-product-panel {
  border-color: rgba(255,255,255,.1);
  background: rgba(28,29,34,.78);
  color: var(--text);
  box-shadow: 0 12px 36px rgba(0,0,0,.22), inset 0 1px 0 rgba(255,255,255,.045);
}
.glass-layout[data-theme='dark'] .product-detail-page .bg-secondary {
  background-color: rgba(255,255,255,.09);
}
.glass-layout[data-theme='dark'] .product-detail-page .bg-muted {
  background-color: rgba(255,255,255,.1);
}
.glass-layout[data-theme='dark'] .product-detail-page .theme-price-original {
  color: var(--muted);
}
.glass-layout[data-theme='dark'] .product-detail-page .prose {
  color: var(--text);
}

/* 深色主题下，详情页中由 Tailwind 显式指定颜色的文字也统一提亮，
   避免 text-foreground / text-card-foreground 仍沿用浅色主题变量而变暗。 */
:global(.glass-layout[data-theme='dark'] .product-detail-page .text-foreground),
:global(.glass-layout[data-theme='dark'] .product-detail-page .text-card-foreground),
:global(.glass-layout[data-theme='dark'] .product-detail-page h1),
:global(.glass-layout[data-theme='dark'] .product-detail-page h2),
:global(.glass-layout[data-theme='dark'] .product-detail-page h3),
:global(.glass-layout[data-theme='dark'] .product-detail-page .prose strong),
:global(.glass-layout[data-theme='dark'] .product-detail-page .prose h1),
:global(.glass-layout[data-theme='dark'] .product-detail-page .prose h2),
:global(.glass-layout[data-theme='dark'] .product-detail-page .prose h3),
:global(.glass-layout[data-theme='dark'] .product-detail-page .prose li),
:global(.glass-layout[data-theme='dark'] .product-detail-page .prose p) {
  color: #f3f4f6;
}

:global(.glass-layout[data-theme='dark'] .product-detail-page .text-muted-foreground) {
  color: #a0a5b0;
}

:global(.glass-layout[data-theme='dark'] .product-detail-page input) {
  color: #f3f4f6;
  caret-color: #f3f4f6;
}
/* 商品详情加载态使用独立的暗色骨架屏，避免白色卡片与亮色占位块突兀。 */
:global(.glass-layout[data-theme='dark'] .product-detail-page .theme-float:has(.theme-skeleton)) {
  border: 1px solid #343943;
  background-color: #1c1f26 !important;
  box-shadow: 0 12px 36px rgba(0, 0, 0, .22), inset 0 1px 0 rgba(255, 255, 255, .045);
}

:global(.glass-layout[data-theme='dark'] .product-detail-page .theme-skeleton) {
  border: 1px solid #343943;
  background-color: #292e38 !important;
  background-image: linear-gradient(100deg, #292e38 8%, #353c49 28%, #292e38 48%) !important;
  background-size: 220% 100% !important;
  animation: product-detail-dark-shimmer 1.6s ease-in-out infinite;
}

@keyframes product-detail-dark-shimmer {
  from { background-position: 100% 0; }
  to { background-position: -120% 0; }
}

@media (prefers-reduced-motion: reduce) {
  :global(.glass-layout[data-theme='dark'] .product-detail-page .theme-skeleton) {
    animation: none;
  }
}

/* 深色模式：规格选中态使用白色描边、黑色底和白色文字，清晰区分当前选择。 */
:global(.glass-layout[data-theme='dark'] .product-detail-page .buy-panel button[aria-pressed='true']) {
  border: 2px solid #f8fafc !important;
  background: #090a0d !important;
  color: #fff !important;
  box-shadow: 0 0 0 1px rgba(248, 250, 252, .16), 0 5px 16px rgba(0, 0, 0, .28) !important;
}
:global(.glass-layout[data-theme='dark'] .product-detail-page .buy-panel button[aria-pressed='false']) {
  border-color: #566174 !important;
  background-color: #252b35 !important;
  color: #f3f4f6 !important;
}
:global(.glass-layout[data-theme='dark'] .product-detail-page .buy-panel button[aria-pressed='false']:hover:not(:disabled)) {
  border-color: #93c5fd !important;
  background-color: #303a49 !important;
}
:global(.glass-layout[data-theme='dark'] .product-detail-page .buy-panel button[aria-pressed]:disabled) {
  opacity: .72 !important;
  filter: saturate(.72);
}
:global(.glass-layout[data-theme='dark'] .product-detail-page .buy-panel button[aria-pressed] span.rounded-full) {
  border-color: rgba(203, 213, 225, .5) !important;
  background-color: rgba(15, 23, 42, .32) !important;
  color: #e2e8f0 !important;
}
:global(.glass-layout[data-theme='dark'] .product-detail-page .buy-panel button[aria-pressed='true'] span.rounded-full) {
  border-color: rgba(219, 234, 254, .65) !important;
  background-color: rgba(15, 23, 42, .28) !important;
  color: #eff6ff !important;
}
:global(.glass-layout[data-theme='dark'] .product-detail-page .buy-panel h2) {
  color: #e5e7eb !important;
}
:global(.glass-layout[data-theme='dark'] .product-detail-page .buy-panel button.bg-foreground) {
  border: 1px solid #e5e7eb !important;
  background-color: #f3f4f6 !important;
  color: #111318 !important;
}
:global(.glass-layout[data-theme='dark'] .product-detail-page .buy-panel button.bg-foreground:hover:not(:disabled)) {
  background-color: #d1d5db !important;
  color: #111318 !important;
}
:global(.glass-layout[data-theme='dark'] .product-detail-page .buy-panel button[class*='bg-secondary']) {
  border: 1px solid #414957 !important;
  background-color: #252b35 !important;
  color: #f3f4f6 !important;
}
:global(.glass-layout[data-theme='dark'] .product-detail-page .buy-panel button[class*='bg-secondary']:hover:not(:disabled)) {
  background-color: #343c49 !important;
}
:global(.glass-layout[data-theme='dark'] .product-detail-page .buy-panel [role='alert']) {
  border-color: #4b5563 !important;
  background-color: #252b35 !important;
  color: #e5e7eb !important;
}
:global(.glass-layout[data-theme='dark'] .product-detail-page .buy-panel [role='alert'] *) {
  color: inherit !important;
}
:global(.glass-layout[data-theme='dark'] .product-detail-page .buy-panel [role='alert'].border-destructive) {
  border-color: rgba(248, 113, 113, .5) !important;
  background-color: rgba(127, 29, 29, .22) !important;
  color: #fecaca !important;
}
:global(.glass-layout[data-theme='dark'] .product-detail-page .buy-panel [role='alert'].border-warning\/40) {
  border-color: rgba(245, 158, 11, .45) !important;
  background-color: rgba(120, 53, 15, .2) !important;
  color: #fde68a !important;
}



/* 商品详情富文本：深色模式覆盖 blockquote、代码块、表格等内容块，
   避免编辑器输出的浅色背景和深色文字在暗色主题下形成白块/文字消失。 */
:global(.glass-layout[data-theme='dark'] .product-detail-page .glass-product-panel .prose blockquote),
:global(.glass-layout[data-theme='dark'] .product-detail-page .glass-product-panel .prose pre),
:global(.glass-layout[data-theme='dark'] .product-detail-page .glass-product-panel .prose table),
:global(.glass-layout[data-theme='dark'] .product-detail-page .glass-product-panel .prose th),
:global(.glass-layout[data-theme='dark'] .product-detail-page .glass-product-panel .prose td) {
  background-color: #252a33 !important;
  border-color: #414957 !important;
  color: #e5e7eb !important;
}
:global(.glass-layout[data-theme='dark'] .product-detail-page .glass-product-panel .prose blockquote p),
:global(.glass-layout[data-theme='dark'] .product-detail-page .glass-product-panel .prose blockquote strong),
:global(.glass-layout[data-theme='dark'] .product-detail-page .glass-product-panel .prose blockquote em),
:global(.glass-layout[data-theme='dark'] .product-detail-page .glass-product-panel .prose blockquote span),
:global(.glass-layout[data-theme='dark'] .product-detail-page .glass-product-panel .prose pre code),
:global(.glass-layout[data-theme='dark'] .product-detail-page .glass-product-panel .prose li),
:global(.glass-layout[data-theme='dark'] .product-detail-page .glass-product-panel .prose p) {
  color: #e5e7eb !important;
}
:global(.glass-layout[data-theme='dark'] .product-detail-page .glass-product-panel .prose [style*='background-color']),
:global(.glass-layout[data-theme='dark'] .product-detail-page .glass-product-panel .prose [style*='background:']) {
  background-color: #252a33 !important;
}
:global(.glass-layout[data-theme='dark'] .product-detail-page .glass-product-panel .prose a) {
  color: #60a5fa !important;
}

/* 深色模式下「返回商品列表」使用黑底白字。 */
:global(.glass-layout[data-theme='dark'] .product-detail-page a.theme-pill-link) {
  border: 1px solid #414957 !important;
  background-color: #090a0d !important;
  color: #fff !important;
  box-shadow: 0 2px 8px rgba(0,0,0,.24) !important;
}
:global(.glass-layout[data-theme='dark'] .product-detail-page a.theme-pill-link:hover) {
  border-color: #687386 !important;
  background-color: #171a20 !important;
  color: #fff !important;
}

/* Classic dark styling for SKU stock badges and quantity stepper. */
:global(.glass-layout[data-theme='dark'] .product-detail-page .buy-panel button[aria-pressed] > span.rounded-full) {
  display: inline-flex;
  align-items: center;
  border-width: 1px !important;
  font-weight: 600 !important;
  letter-spacing: .01em;
}
:global(.glass-layout[data-theme='dark'] .product-detail-page .buy-panel button[aria-pressed]:not(:disabled) > span.rounded-full) {
  border-color: rgba(48, 209, 88, .34) !important;
  background: rgba(48, 209, 88, .13) !important;
  color: #30d158 !important;
}
:global(.glass-layout[data-theme='dark'] .product-detail-page .buy-panel button[aria-pressed]:disabled > span.rounded-full) {
  border-color: rgba(255, 69, 58, .34) !important;
  background: rgba(255, 69, 58, .13) !important;
  color: #ff6961 !important;
}
:global(.glass-layout[data-theme='dark'] .product-detail-page .buy-panel div.flex.items-center.rounded-full.bg-secondary) {
  gap: 4px;
  padding: 4px !important;
  border: 1px solid rgba(255,255,255,.14) !important;
  border-radius: 12px !important;
  background: #2c2c2e !important;
}
:global(.glass-layout[data-theme='dark'] .product-detail-page .buy-panel div.flex.items-center.rounded-full.bg-secondary > button) {
  width: 36px;
  height: 36px;
  border: 1px solid transparent !important;
  border-radius: 9px !important;
  background: #3a3a3c !important;
  color: #f5f5f7 !important;
}
:global(.glass-layout[data-theme='dark'] .product-detail-page .buy-panel div.flex.items-center.rounded-full.bg-secondary > button:hover:not(:disabled)) {
  border-color: rgba(10,132,255,.5) !important;
  background: #48484a !important;
  color: #fff !important;
}
:global(.glass-layout[data-theme='dark'] .product-detail-page .buy-panel div.flex.items-center.rounded-full.bg-secondary > button:disabled) {
  background: #242426 !important;
  color: #636366 !important;
  opacity: .65 !important;
}
:global(.glass-layout[data-theme='dark'] .product-detail-page .buy-panel div.flex.items-center.rounded-full.bg-secondary > input) {
  width: 44px;
  height: 36px;
  border: 0 !important;
  border-radius: 8px;
  background: transparent !important;
  color: #f5f5f7 !important;
  font-weight: 700;
}

</style>
