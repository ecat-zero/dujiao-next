<template>
  <div class="glass-products-page glass-home min-h-screen bg-background pb-16 text-foreground">
    <h1 class="sr-only">{{ t('nav.products') }}</h1>
    <ProductCatalog
      class="glass-home__catalog"
      :layout="isListMode ? 'list' : 'grid'"
      home-route-name="products"
      @category-name="seoCategoryName = $event"
    />
  </div>
</template>

<script setup lang="ts">
import { computed, ref } from 'vue'
import { useRoute } from 'vue-router'
import { useI18n } from 'vue-i18n'
import { usePageSeo } from '@/composables/usePageSeo'
import { useAppStore } from '@/stores/app'
import ProductCatalog from './components/ProductCatalog.vue'

const { t } = useI18n()
const route = useRoute()
const appStore = useAppStore()
const isListMode = computed(() => appStore.config?.template_mode === 'list')

const seoCategoryName = ref('')
usePageSeo({
  canonicalPath: () => route.path,
  title: () => {
    if (route.name === 'category-products') {
      return seoCategoryName.value || t('nav.products')
    }
    return t('nav.products')
  },
})
</script>


<style>
/* 商品页复用首页商品目录的 Glass 筛选与卡片布局 */
.glass-products-page .glass-home__catalog { display:block; padding:1.25rem 0 3.5rem; }
.glass-products-page .glass-home__catalog .container {
  display:block; width:min(calc(100% - 2rem),812px); max-width:812px;
  margin-left:auto; margin-right:auto; padding-left:0; padding-right:0;
}
.glass-products-page .glass-home__catalog .catalog-aside {
  position:static; width:100%; max-height:none; overflow:visible; margin:0 0 16px;
  padding:0; border:0; border-radius:0; background:transparent; box-shadow:none;
}
.glass-products-page .glass-home__catalog .catalog-aside > div:first-child { display:block; width:100%; }
.glass-products-page .glass-home__catalog .catalog-aside > div:first-child > div { width:100%; }
.glass-products-page .glass-home__catalog .catalog-aside > div:first-child > button { display:none; }
.glass-products-page .glass-home__catalog .catalog-search {
  width:100%; height:44px; border:0; border-radius:14px; padding-left:44px;
  background:#f1f2f4; box-shadow:none; font-size:14px;
}
.glass-products-page .glass-home__catalog .catalog-rail { display:flex !important; gap:.5rem; margin-top:1rem; padding:.15rem 0 .65rem; overflow-x:auto; background:transparent; box-shadow:none; }
.glass-products-page .glass-home__catalog .catalog-primary-rail {
  display:flex !important; flex-wrap:wrap; align-items:center; gap:9px; margin-top:14px;
  padding:0; overflow:visible; border:0; border-radius:0; background:transparent; box-shadow:none;
}
.glass-products-page .glass-home__catalog .catalog-primary-rail > button {
  display:inline-flex; width:auto; min-width:max-content; min-height:40px; align-items:center; justify-content:center;
  padding:0 17px; border:1px solid #e1e3e7; border-radius:999px; color:#555b64; background:#fff;
  font-size:14px; font-weight:550; white-space:nowrap;
}
/* 商品页一级分类选中态与首页统一：蓝底白字；二级分类样式保持不变。 */
.glass-products-page .glass-home__catalog .catalog-primary-rail > button[aria-pressed='true'] { border-color:#2563eb; color:#fff; background:#2563eb; }
.glass-products-page .glass-home__catalog .catalog-secondary-wrap { width:100%; margin-top:10px; }
.glass-products-page .glass-home__catalog .catalog-secondary-rail { display:flex; flex-wrap:wrap; align-items:center; gap:7px 16px; }
.glass-products-page .glass-home__catalog .catalog-secondary-chip { min-height:34px; padding:0 12px; border:0; border-radius:9px; color:#646a73; background:transparent; font-size:14px; white-space:nowrap; }
.glass-products-page .glass-home__catalog .catalog-secondary-chip.is-active { color:#22262c; background:#eceef1; font-weight:650; }
.glass-products-page .glass-home__catalog .catalog-swipe-hint { display:none; }
.glass-products-page .glass-home__catalog .grid.grid-cols-2 { grid-template-columns:repeat(2,minmax(0,1fr)); }
.glass-products-page .glass-home__catalog .pcard { min-width:0; padding:.55rem; border:1px solid rgba(127,127,127,.2); border-radius:1rem; background:var(--surface,hsl(var(--card))); box-shadow:0 4px 14px rgba(20,30,50,.045); }
.glass-products-page .glass-home__catalog .pcard > div:nth-child(2) { padding:.55rem .15rem .15rem; }
.glass-products-page .glass-home__catalog .pcard-description { display:none; }
.glass-products-page .glass-home__catalog .pcard h3 { min-height:2.5em; color:#17191d; font-size:.95rem; font-weight:750; line-height:1.3; }
.glass-products-page .glass-home__catalog .pcard .pcard-cart { width:100%; height:2.45rem; margin-top:.65rem; border-radius:.8rem; }
@media (min-width:768px) {
  .glass-products-page .glass-home__catalog .grid.grid-cols-2 { grid-template-columns:repeat(4,minmax(0,1fr)); }
}
@media (max-width:767px) {
  .glass-products-page .glass-home__catalog .catalog-primary-rail { flex-wrap:nowrap; gap:8px; margin-top:12px; padding:0 0 3px; overflow-x:auto; overflow-y:hidden; scrollbar-width:none; -webkit-overflow-scrolling:touch; }
  .glass-products-page .glass-home__catalog .catalog-primary-rail::-webkit-scrollbar,
  .glass-products-page .glass-home__catalog .catalog-secondary-rail::-webkit-scrollbar { display:none; }
  .glass-products-page .glass-home__catalog .catalog-primary-rail > button { flex:0 0 auto; min-height:40px; padding:0 16px; border-radius:14px; }
  .glass-products-page .glass-home__catalog .catalog-secondary-wrap { margin-top:8px; }
  .glass-products-page .glass-home__catalog .catalog-secondary-rail { flex-wrap:nowrap; gap:4px; overflow-x:auto; scrollbar-width:none; }
  .glass-products-page .glass-home__catalog .catalog-secondary-chip { flex:0 0 auto; min-height:36px; padding:0 12px; }
  .glass-products-page .glass-home__catalog .catalog-swipe-hint { display:flex; align-items:center; gap:10px; margin-top:8px; color:#969ba3; font-size:11px; line-height:1; text-align:center; }
  .glass-products-page .glass-home__catalog .catalog-swipe-hint::before,
  .glass-products-page .glass-home__catalog .catalog-swipe-hint::after { height:1px; flex:1 1 0; background:#e2e4e8; content:''; }
  .glass-products-page .glass-home__catalog .grid.grid-cols-2 { gap:.9rem .75rem; }
  .glass-products-page .glass-home__catalog .pcard h3 { min-height:2.5em; }
}

/* 商品页跟随 GlassLayout 的 data-theme，不依赖全局 .dark class */
.glass-layout[data-theme='dark'] .glass-products-page {
  background: var(--page-bg);
  color: var(--text);
}

.glass-layout[data-theme='dark'] .glass-products-page .glass-home__catalog .catalog-search {
  color: #fff;
  background: #090a0d;
  border: 1px solid #383d47;
}
.glass-layout[data-theme='dark'] .glass-products-page .glass-home__catalog .catalog-search::placeholder {
  color: hsl(var(--muted-foreground));
}
.glass-layout[data-theme='dark'] .glass-products-page .glass-home__catalog .catalog-primary-rail > button {
  color: hsl(var(--foreground));
  background: hsl(var(--muted) / .45);
  border-color: hsl(var(--border));
}
.glass-layout[data-theme='dark'] .glass-products-page .glass-home__catalog .catalog-primary-rail > button[aria-pressed='true'] {
  color: hsl(var(--primary-foreground));
  background: hsl(var(--primary));
  border-color: hsl(var(--primary));
}
.glass-layout[data-theme='dark'] .glass-products-page .glass-home__catalog .catalog-secondary-chip {
  color: hsl(var(--muted-foreground));
}
.glass-layout[data-theme='dark'] .glass-products-page .glass-home__catalog .catalog-secondary-chip.is-active {
  color: hsl(var(--foreground));
  background: hsl(var(--muted));
}
.glass-layout[data-theme='dark'] .glass-products-page .glass-home__catalog .pcard h3 {
  color: hsl(var(--foreground));
}
.glass-layout[data-theme='dark'] .glass-products-page .glass-home__catalog .pcard {
  background: hsl(var(--card));
  border-color: hsl(var(--border) / .8);
  box-shadow: 0 4px 14px rgba(0,0,0,.18);
}
.glass-layout[data-theme='dark'] .glass-products-page .glass-home__catalog .catalog-swipe-hint {
  color: hsl(var(--muted-foreground));
}
.glass-layout[data-theme='dark'] .glass-products-page .glass-home__catalog .catalog-swipe-hint::before,
.glass-layout[data-theme='dark'] .glass-products-page .glass-home__catalog .catalog-swipe-hint::after {
  background: hsl(var(--border));
}

/* 商品页卡片模式：深色主题下购买按钮始终黑底白字（含 hover/disabled）。 */
.glass-layout[data-theme='dark'] .glass-products-page .glass-home__catalog .pcard .pcard-cart,
.glass-layout[data-theme='dark'] .glass-products-page .glass-home__catalog .pcard .pcard-cart:hover,
.glass-layout[data-theme='dark'] .glass-products-page .glass-home__catalog .pcard .pcard-cart:disabled {
  border: 1px solid #343943 !important;
  background: #090a0d !important;
  color: #fff !important;
}

</style>
