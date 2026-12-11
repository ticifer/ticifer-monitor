<template>
  <footer class="footer status-bar">
    <span
      class="footer-version"
      :aria-label="updateTitle || undefined"
      :tabindex="hasWorkersUpdate ? 0 : undefined"
    >
      <span>V{{ VERSION }}</span>
      <span
        v-if="hasWorkersUpdate"
        class="version-update-dot"
        aria-hidden="true"
      ></span>
      <span
        v-if="hasWorkersUpdate"
        class="version-update-tooltip"
        role="tooltip"
      >{{ updateTitle }}</span>
    </span>
    <span v-if="footerLink">
      {{ footerPrefix }} <a :href="footerLink" target="_blank" rel="noopener noreferrer">{{ footerLabel }}</a>
    </span>
    <span v-else>{{ footerPlainText }}</span>
  </footer>
</template>

<script setup>
import { computed, inject } from 'vue'
import { LAST_WORKERS_VERSION, VERSION } from '../utils/api'
import { useTranslation } from '../utils/i18n'
import { normalizeThemeOptions } from '../utils/themeOptions'

const trans = useTranslation()
const appConfig = inject('appConfig', null)

const DEFAULT_LABEL = 'CF-Server-Monitor'
const DEFAULT_LINK = 'https://github.com/huilang-me/CF-Server-Monitor'
const DEFAULT_PREFIX = 'Powered by'

const footerOptions = computed(() => normalizeThemeOptions(appConfig?.theme_options))

// 只接受 http/https，避免 javascript: 之类的注入。
const safeLink = (value) => {
  const raw = String(value || '').trim()
  if (!raw) return ''
  try {
    const url = new URL(raw)
    return url.protocol === 'http:' || url.protocol === 'https:' ? url.href : ''
  } catch (_) {
    return ''
  }
}

// footer_text 两种写法：
//   1) 含 {link} 占位：拆成「前缀 + 链接文字」，配合 footer_link 形成可点击徽章
//      （如 "Powered by {link}" → "Powered by [链接文字]"）
//   2) 纯文字：整段原样显示，不生成链接（如 "© 2026 我的博客"）
const footerParts = computed(() => {
  const text = String(footerOptions.value.footer_text || '').trim()
  if (text.includes('{link}')) {
    const [prefix = '', label = ''] = text.split('{link}')
    return { prefix: prefix.trim(), label: label.trim() || DEFAULT_LABEL }
  }
  return { prefix: '', label: '', plain: text }
})

const footerPrefix = computed(() => footerParts.value.prefix || DEFAULT_PREFIX)
const footerLabel = computed(() => footerParts.value.label || DEFAULT_LABEL)
const footerPlainText = computed(() => footerParts.value.plain || `${DEFAULT_PREFIX} ${DEFAULT_LABEL}`)
// 未配置 footer_link 时：有 {link} 占位则用默认项目地址，纯文字则不生成链接
const footerLink = computed(() => {
  const configured = safeLink(footerOptions.value.footer_link)
  if (configured) return configured
  return footerParts.value.plain ? '' : DEFAULT_LINK
})

const currentVersion = computed(() => String(VERSION.value || '').trim())
const latestWorkersVersion = computed(() => String(LAST_WORKERS_VERSION.value || '').trim())
const hasWorkersUpdate = computed(() => latestWorkersVersion.value && currentVersion.value && latestWorkersVersion.value !== currentVersion.value)
const updateTitle = computed(() => {
  if (!hasWorkersUpdate.value) return ''
  return `${trans.value.workersUpdateAvailable || 'New version'} V${latestWorkersVersion.value}`
})
</script>

