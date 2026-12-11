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
    <span v-if="segments.linkText">
      <template v-if="segments.before">{{ segments.before }} </template><a :href="segments.href" target="_blank" rel="noopener noreferrer">{{ segments.linkText }}</a><template v-if="segments.after"> {{ segments.after }}</template>
    </span>
    <span v-else>{{ segments.before }}</span>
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
  const raw = String(value ?? '').trim()
  if (!raw) return ''
  try {
    const url = new URL(raw)
    return url.protocol === 'http:' || url.protocol === 'https:' ? url.href : ''
  } catch (_) {
    return ''
  }
}

// 解析 footer_text（方括号标记可点击部分，未标记部分按纯文字渲染）：
//   「前缀 [链接文字] 后缀」如 `Powered by [CF-Server-Monitor]`、`© 2026 [我的博客] 版权所有`
//   纯文字（无方括号）如 `© 2026 我的博客`——配置了合法 footer_link 时整段可点击
// 正则排除嵌套方括号（[^\[\]]+）；方括号内容为空白时按纯文字处理，不丢弃前后缀。
const footerParts = computed(() => {
  const text = String(footerOptions.value.footer_text ?? '').trim()
  const match = text.match(/^(.*?)\[([^\[\]]+)\](.*)$/)
  if (match && match[2].trim()) {
    return { prefix: match[1].trim(), label: match[2].trim(), suffix: match[3].trim(), plain: '' }
  }
  return { prefix: '', label: '', suffix: '', plain: text }
})

// 统一输出渲染段：{ before, linkText, after, href }
const segments = computed(() => {
  const href = safeLink(footerOptions.value.footer_link)
  const p = footerParts.value
  if (p.label) {
    // 方括号写法：链接文字来自方括号，未配 footer_link 时回退默认项目地址
    return { before: p.prefix, linkText: p.label, after: p.suffix, href: href || DEFAULT_LINK }
  }
  if (p.plain) {
    // 纯文字：配了合法链接则整段可点击，否则纯文本展示
    return href
      ? { before: '', linkText: p.plain, after: '', href }
      : { before: p.plain, linkText: '', after: '', href: '' }
  }
  // 未配置 footer_text：保持项目默认徽章
  return { before: DEFAULT_PREFIX, linkText: DEFAULT_LABEL, after: '', href: href || DEFAULT_LINK }
})

const currentVersion = computed(() => String(VERSION.value || '').trim())
const latestWorkersVersion = computed(() => String(LAST_WORKERS_VERSION.value || '').trim())
const hasWorkersUpdate = computed(() => latestWorkersVersion.value && currentVersion.value && latestWorkersVersion.value !== currentVersion.value)
const updateTitle = computed(() => {
  if (!hasWorkersUpdate.value) return ''
  return `${trans.value.workersUpdateAvailable || 'New version'} V${latestWorkersVersion.value}`
})
</script>
