<template>
  <div class="glass-layout" :data-theme="theme">
    <!-- 顶部导航：品牌标识、游客查单、主题切换和菜单入口 -->
    <header class="site-header">
      <a class="brand" href="/" :aria-label="t('nav.home')">
        <img v-if="brandLogo" class="brand-logo" :src="brandLogo" :alt="brandSiteName" />
        <span class="brand-name">{{ brandSiteName }}</span>
      </a>

      <div class="header-actions">
        <router-link class="order-link" to="/guest/orders">{{ t('navbar.guestOrders') }}</router-link>
        <button
          type="button"
          class="grid h-8 w-8 place-items-center rounded-full text-muted-foreground transition-colors hover:bg-secondary hover:text-foreground"
          :aria-label="t('resellerConsole.common.toggleTheme')"
          @click="toggleTheme"
        >
          <Sun v-if="theme === 'dark'" class="h-4 w-4" />
          <Moon v-else class="h-4 w-4" />
        </button>
        <button
          class="icon-button menu-button"
          type="button"
          :aria-label="t('navbar.more')"
          :aria-expanded="drawerOpen"
          @click="drawerOpen = true"
        >
          <svg viewBox="0 0 24 24" aria-hidden="true">
            <path d="M4 7h16M4 12h16M4 17h16" />
          </svg>
        </button>
      </div>
    </header>

    <!-- 侧滑菜单：点击右上角菜单按钮后展开 -->
    <Transition name="drawer">
      <div v-if="drawerOpen" class="drawer-backdrop" @click.self="drawerOpen = false">
        <nav class="side-drawer" :aria-label="t('navbar.more')">
          <!-- 菜单标题 -->
          <div class="drawer-heading">
            <span>{{ t('navbar.more') }}</span>
            <button class="icon-button" type="button" :aria-label="t('common.cancel')" @click="drawerOpen = false">
              <svg viewBox="0 0 24 24" aria-hidden="true">
                <path d="m6 6 12 12M18 6 6 18" />
              </svg>
            </button>
          </div>

          <!-- 后台配置的导航入口，与经典模板移动端菜单保持一致 -->
          <div class="drawer-nav-links">
            <template v-for="item in secondaryNavItems" :key="item.key">
              <router-link
                v-if="item.type === 'route'"
                :to="item.path"
                class="drawer-link"
                @click="drawerOpen = false"
              >
                <component :is="item.icon" class="drawer-link-icon" />
                {{ item.label }}
              </router-link>
              <a
                v-else
                :href="item.path"
                :target="item.target"
                rel="noopener noreferrer"
                class="drawer-link"
                @click="drawerOpen = false"
              >
                <component :is="item.icon" class="drawer-link-icon" />
                {{ item.label }}
              </a>
            </template>
            <router-link
              v-if="!userAuthStore.isAuthenticated"
              class="drawer-link"
              to="/guest/orders"
              @click="drawerOpen = false"
            >
              <ClipboardList class="drawer-link-icon" />
              {{ t('navbar.guestOrders') }}
            </router-link>
          </div>
          <button
            v-if="userAuthStore.isAuthenticated"
            class="drawer-link drawer-logout"
            type="button"
            @click="userAuthStore.logout(); drawerOpen = false"
          >
            <LogOut class="drawer-link-icon" />
            {{ t('navbar.logout') }}
          </button>

          <!-- 语言选择区域 -->
          <div class="drawer-language">
            <div class="language-heading">{{ t('navbar.selectLanguage') }}</div>
            <button
              v-for="lang in languages"
              :key="lang.code"
              class="language-option"
              type="button"
              :class="{ 'is-active': appStore.locale === lang.code }"
              @click="changeLanguage(lang.code)"
            >
              <span>{{ lang.name }}</span>
              <span v-if="appStore.locale === lang.code" class="language-check" aria-hidden="true"></span>
            </button>
          </div>
        </nav>
      </div>
    </Transition>

    <!-- 页面主体：子页面内容通过 slot 注入 -->
    <main class="main-content">
      <slot />
    </main>

    <!-- 页脚：品牌简介、快速链接和版权信息 -->
    <footer class="site-footer">
      <div class="footer-inner">
        <section class="footer-brand">
          <a class="brand footer-logo" href="/">
            <img v-if="brandLogo" class="brand-logo" :src="brandLogo" :alt="brandSiteName" />
            <span class="brand-name">{{ brandSiteName }}</span>
          </a>
          <p>{{ brandDescription || t('footer.description') }}</p>
        </section>

        <section class="footer-nav">
          <h2>{{ t('footer.quickLinks') }}</h2>
          <nav class="footer-quick-links" aria-label="Footer quick links">
            <router-link to="/privacy">{{ t('footer.privacy') }}</router-link>
            <span aria-hidden="true">|</span>
            <router-link to="/terms">{{ t('footer.terms') }}</router-link>
            <template v-if="blogEnabled">
              <span aria-hidden="true">|</span>
              <router-link to="/blog">{{ t('nav.blog') }}</router-link>
            </template>
            <template v-if="noticeEnabled">
              <span aria-hidden="true">|</span>
              <router-link to="/notice">{{ t('nav.notice') }}</router-link>
            </template>
            <template v-if="aboutEnabled">
              <span aria-hidden="true">|</span>
              <router-link to="/about">{{ t('nav.about') }}</router-link>
            </template>
            <template v-for="item in customNavItems" :key="item.key">
              <span aria-hidden="true">|</span>
              <router-link v-if="item.type === 'route'" :to="item.path">{{ item.label }}</router-link>
              <a v-else :href="item.path" :target="item.target" rel="noopener noreferrer">{{ item.label }}</a>
            </template>
          </nav>
        </section>
      </div>
      <div class="footer-bottom">
        <span>© {{ currentYear }} {{ t('common.siteName') }}. {{ t('footer.rights') }}.</span>
      </div>
    </footer>

    <!-- Apple 风格液态玻璃底部导航：固定三个入口：首页、购物车、我的 -->
    <GlassBottomNav />

    <!-- 返回顶部：页面滚动一定距离后显示 -->
    <button
      v-show="showBackToTop"
      class="back-to-top"
      type="button"
      :aria-label="t('common.backToTop')"
      :title="t('common.backToTop')"
      @click="backToTop"
    >
      <svg viewBox="0 0 24 24" aria-hidden="true">
        <path d="m6 14 6-6 6 6M12 8v12" />
      </svg>
    </button>
  </div>
</template>

<script setup lang="ts">
import '../styles/glass.css'
import { computed, onMounted, onUnmounted, ref, watch } from 'vue'
import { useI18n } from 'vue-i18n'
import { Moon, Sun, ClipboardList, LogOut } from 'lucide-vue-next'
import GlassBottomNav from '../components/GlassBottomNav.vue'
import { useAppStore } from '@/stores/app'
import { useUserAuthStore } from '@/stores/userAuth'
import { getImageUrl } from '@/utils/image'
import { useNavConfig } from '@/composables/useNavConfig'
import { useFooterConfig } from '@/composables/useFooterConfig'
import { useTheme } from '@/utils/theme'

const { t } = useI18n()
const appStore = useAppStore()
const userAuthStore = useUserAuthStore()
const { blogEnabled, noticeEnabled, aboutEnabled, customNavItems, secondaryNavItems } = useNavConfig()
const { brandDescription } = useFooterConfig()
const brandSiteName = computed(() => {
  const name = String(appStore.config?.brand?.site_name || '').trim()
  return name || 'Dujiao-Next'
})
const brandLogo = computed(() => {
  const logo = String(appStore.config?.brand?.site_logo || '').trim()
  return logo ? getImageUrl(logo) : ''
})

const languages = [
  { code: 'zh-CN', name: '简体中文' },
  { code: 'zh-TW', name: '繁體中文' },
  { code: 'en-US', name: 'English' },
]

const changeLanguage = (langCode: string) => {
  appStore.setLocale(langCode)
  drawerOpen.value = false
}

const { theme, toggleTheme } = useTheme()

// Match mobile browser chrome (address/status/navigation bars) to the active theme.
watch(theme, (value) => {
  if (typeof document === 'undefined') return
  const isDark = value === 'dark'
  document.documentElement.style.colorScheme = isDark ? 'dark' : 'light'
  let themeColor = document.querySelector<HTMLMetaElement>('meta[name="theme-color"]')
  if (!themeColor) {
    themeColor = document.createElement('meta')
    themeColor.name = 'theme-color'
    document.head.appendChild(themeColor)
  }
  themeColor.content = isDark ? '#000000' : '#f7f8fa'
}, { immediate: true })
const drawerOpen = ref(false)
const showBackToTop = ref(false)
const currentYear = new Date().getFullYear()


const handleScroll = () => {
  showBackToTop.value = window.scrollY > 320
}

const backToTop = () => {
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

onMounted(() => {
  handleScroll()
  window.addEventListener('scroll', handleScroll, { passive: true })
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>

