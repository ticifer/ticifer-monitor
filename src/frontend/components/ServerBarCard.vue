<template>
  <router-link :to="to" class="server-card server-card-rich" :data-region="regionCode">
    <!-- 区块1：头部 -->
    <div class="rc-header">
      <div class="server-identity">
        <span v-if="regionCode && regionCode !== 'xx'" class="country-os-icons">
          <img class="flag-img" :src="getPublicAssetUrl('flags/' + regionCode + '.svg')" :alt="regionCode">
        </span>
        <span v-else class="country-os-icons">
          <span class="flag-fallback">🏳️</span>
        </span>
        <span class="rc-name">{{ server.name }}</span>
      </div>
      <div class="rc-header-right">
        <span v-if="sysConfig.show_price && priceText" class="rc-price">
          <svg class="rc-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"/><path d="M16 8h-6a2 2 0 1 0 0 4h4a2 2 0 1 1 0 4H8"/><path d="M12 18V6"/></svg>
          {{ priceText }}
        </span>
        <OsIcon :os="server.os" />
      </div>
    </div>

    <!-- 区块1：徽章行（有任一内容才渲染，避免空行） -->
    <div class="rc-badges-row" v-if="hasPublicIPv4 || hasPublicIPv6 || tagList.length || !isOnline">
      <div class="rc-badges">
        <span v-if="hasPublicIPv4" class="rc-badge">IPv4</span>
        <span v-if="hasPublicIPv6" class="rc-badge">IPv6</span>
      </div>
      <div class="rc-tags">
        <span v-if="!isOnline" class="rc-offline-badge">{{ trans.offline }}</span>
        <span v-for="(tag, index) in tagList" :key="tag" :class="['badge', 'badge-tag', tagColorClass(index)]">{{ tag }}</span>
      </div>
    </div>

    <!-- 区块1：四宫格 CPU/内存/磁盘/负载 -->
    <div class="rc-grid">
      <div class="rc-cell" v-for="cell in gridCells" :key="cell.key">
        <div class="rc-cell-head">
          <span class="rc-cell-label">
            <svg v-if="cell.key === 'cpu'" class="rc-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="4" y="4" width="16" height="16" rx="2"/><rect x="9" y="9" width="6" height="6"/><path d="M15 2v2M15 20v2M9 2v2M9 20v2M2 15h2M2 9h2M20 15h2M20 9h2"/></svg>
            <svg v-else-if="cell.key === 'ram'" class="rc-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M2 7a2 2 0 0 1 2-2h16a2 2 0 0 1 2 2v5a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1Z"/><path d="M2 15h20"/><path d="M6 19v-3M10 19v-3M14 19v-3M18 19v-3"/></svg>
            <svg v-else-if="cell.key === 'disk'" class="rc-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="22" x2="2" y1="12" y2="12"/><path d="M5.45 5.11 2 12v6a2 2 0 0 0 2 2h16a2 2 0 0 0 2-2v-6l-3.45-6.89A2 2 0 0 0 16.76 4H7.24a2 2 0 0 0-1.79 1.11z"/><line x1="6" x2="6.01" y1="16" y2="16"/><line x1="10" x2="10.01" y1="16" y2="16"/></svg>
            <svg v-else class="rc-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="m12 14 4-4"/><path d="M3.34 19a10 10 0 1 1 17.32 0"/></svg>
            {{ cell.label }}
          </span>
          <span class="rc-cell-value">{{ cell.value }}<span v-if="cell.unit" class="rc-cell-unit">{{ cell.unit }}</span></span>
        </div>
        <div class="rc-cell-sub">{{ cell.sub }}</div>
        <div class="rc-segbar">
          <span
            v-for="(op, i) in cell.segs"
            :key="i"
            class="rc-seg"
            :style="op > 0 ? { background: cell.color, opacity: op === 1 ? 1 : Math.max(0.3, op) } : {}"
          ></span>
        </div>
      </div>
    </div>

    <!-- 区块2：上行/下行实时速率 -->
    <div class="rc-speed-row">
      <div class="rc-speed-item">
        <div class="rc-speed-head">
          <span class="rc-speed-label">
            <svg class="rc-icon rc-icon-blue" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 19V5"/><path d="m5 12 7-7 7 7"/></svg>
            {{ trans.uplink }}
          </span>
          <span class="rc-speed-num">{{ upSpeed.value }}<span class="rc-speed-unit">{{ upSpeed.unit }}</span></span>
        </div>
        <div class="rc-live-row">
          <span class="rc-dots-live">
            <i v-for="i in 18" :key="i" class="rc-dot" :style="{ opacity: 0.55 + (i % 3) * 0.15 }"></i>
          </span>
          <span class="rc-live-mark"><i class="rc-live-dot"></i>{{ trans.realtime }}</span>
        </div>
      </div>
      <div class="rc-speed-item">
        <div class="rc-speed-head">
          <span class="rc-speed-label">
            <svg class="rc-icon rc-icon-green" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 5v14"/><path d="m19 12-7 7-7-7"/></svg>
            {{ trans.downlink }}
          </span>
          <span class="rc-speed-num">{{ downSpeed.value }}<span class="rc-speed-unit">{{ downSpeed.unit }}</span></span>
        </div>
        <div class="rc-live-row">
          <span class="rc-dots-live">
            <i v-for="i in 18" :key="i" class="rc-dot" :style="{ opacity: 0.55 + (i % 3) * 0.15 }"></i>
          </span>
          <span class="rc-live-mark"><i class="rc-live-dot"></i>{{ trans.realtime }}</span>
        </div>
      </div>
    </div>

    <!-- 区块2：本期出站/入站 -->
    <div class="rc-flow-row">
      <span class="rc-flow-item">
        <svg class="rc-icon rc-icon-blue" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"/><path d="m16 8-4 4"/><path d="M16 8h-4"/><path d="M16 8v4"/></svg>
        {{ trans.periodOut }}
        <b class="rc-flow-val">{{ totalTxMonthly }}</b>
      </span>
      <span class="rc-flow-item">
        <svg class="rc-icon rc-icon-green" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"/><path d="m16 16-4-4"/><path d="M16 16h-4"/><path d="M16 16v-4"/></svg>
        {{ trans.periodIn }}
        <b class="rc-flow-val">{{ totalRxMonthly }}</b>
      </span>
    </div>

    <!-- 区块3：剩余流量（受后台 show_tf 开关控制） -->
    <div class="rc-quota" v-if="sysConfig.show_tf && quotaInfo">
      <div class="rc-quota-head">
        <span class="rc-quota-left">
          <svg class="rc-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><ellipse cx="12" cy="5" rx="9" ry="3"/><path d="M3 5V19A9 3 0 0 0 21 19V5"/><path d="M3 12A9 3 0 0 0 21 12"/></svg>
          {{ trans.remainingTraffic }} <b>{{ quotaInfo.remainingText }} · {{ quotaInfo.estimateText }}</b>
        </span>
        <span class="rc-quota-right">{{ quotaInfo.usedText }} / {{ quotaInfo.limitText }}</span>
      </div>
      <div class="rc-segbar rc-segbar-lg">
        <span
          v-for="(op, i) in quotaInfo.segs"
          :key="i"
          class="rc-seg"
          :style="op > 0 ? { background: getUsageColor(quotaInfo.percent), opacity: op === 1 ? 1 : Math.max(0.3, op) } : {}"
        ></span>
      </div>
    </div>

    <!-- 区块4：TCP/UDP 连接 -->
    <div class="rc-conn-row">
      <span class="rc-conn-item">
        <svg class="rc-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="16" y="16" width="6" height="6" rx="1"/><rect x="2" y="16" width="6" height="6" rx="1"/><rect x="9" y="2" width="6" height="6" rx="1"/><path d="M5 16v-3a1 1 0 0 1 1-1h12a1 1 0 0 1 1 1v3"/><path d="M12 12V8"/></svg>
        {{ trans.tcpConnLabel }}
        <b class="rc-conn-val">{{ tcpConn }}</b>
      </span>
      <span class="rc-conn-item">
        <svg class="rc-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="16" y="16" width="6" height="6" rx="1"/><rect x="2" y="16" width="6" height="6" rx="1"/><rect x="9" y="2" width="6" height="6" rx="1"/><path d="M5 16v-3a1 1 0 0 1 1-1h12a1 1 0 0 1 1 1v3"/><path d="M12 12V8"/></svg>
        {{ trans.udpConnLabel }}
        <b class="rc-conn-val">{{ udpConn }}</b>
      </span>
    </div>

    <!-- 区块5：三网延迟/丢包 -->
    <div class="rc-latency" v-if="sysConfig.show_three_net_details && hasThreeNetDetails">
      <div class="rc-lat-row" v-for="row in latencyRows" :key="row.key">
        <div class="rc-lat-head">
          <span class="rc-lat-left">
            <span class="rc-lat-label">{{ row.label }}</span>
            <span class="rc-lat-ping" :style="{ color: row.pingColor }">{{ row.pingValue }}<span v-if="row.pingUnit" class="rc-lat-unit">{{ row.pingUnit }}</span></span>
          </span>
          <span class="rc-lat-right">
            <span class="rc-lat-loss" :style="{ color: row.lossColor }">{{ row.lossValue }}<span v-if="row.hasLoss" class="rc-lat-unit">%</span></span>
          </span>
        </div>
        <div class="rc-lat-bars">
          <span class="rc-lat-bar">
            <i v-for="(point, i) in row.pingCells" :key="'p' + i" class="rc-lat-cell" :style="{ background: point }"></i>
          </span>
          <span class="rc-lat-bar">
            <i v-for="(point, i) in row.lossCells" :key="'l' + i" class="rc-lat-cell" :style="{ background: point }"></i>
          </span>
        </div>
      </div>
    </div>
    <ServerLatencyPanel
      v-else
      :show-three-net-details="false"
      :has-three-net-details="false"
      :three-net-details="threeNetDetails"
      :show-ping-fallback="threeNetPanelCount > 0"
      :has-ping-data="hasPingData"
      :ping-list="pingList"
      :timeout-text="trans.timeout"
      :get-ping-color="getPingColor"
      :get-loss-color="getLossColor"
      :format-ping-value="formatPingValue"
      :format-loss-value="formatLossValue"
      :is-ping-valid="isPingValid"
    />

    <!-- 区块6：页脚 在线/到期 -->
    <div class="rc-footer" v-if="uptimeDays !== null || (sysConfig.show_expire && expireText)">
      <span class="rc-footer-item" v-if="uptimeDays !== null">
        <svg class="rc-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 12a9 9 0 0 1 9-9 9.75 9.75 0 0 1 6.74 2.74L21 8"/><path d="M21 3v5h-5"/><path d="M21 12a9 9 0 0 1-9 9 9.75 9.75 0 0 1-6.74-2.74L3 16"/><path d="M8 16H3v5"/></svg>
        {{ trans.online }}
        <b class="rc-footer-uptime">{{ uptimeDays }}<span class="rc-cell-unit">{{ trans.days }}</span></b>
      </span>
      <span class="rc-footer-item rc-footer-item-right" v-if="sysConfig.show_expire && expireText">
        <svg class="rc-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M8 2v4"/><path d="M16 2v4"/><rect x="3" y="4" width="18" height="18" rx="2"/><path d="M3 10h18"/></svg>
        {{ trans.expireShort }}
        <b class="rc-footer-expire-val" :class="{ 'rc-expired': isExpired }">{{ expireText }}</b>
      </span>
    </div>
  </router-link>
</template>

<script setup>
import { computed } from 'vue'
import OsIcon from './OsIcon.vue'
import ServerLatencyPanel from './ServerLatencyPanel.vue'
import { DEFAULT_SERVER_CARD_CONFIG, useServerCardData } from '../composables/useServerCardData'

const props = defineProps({
  server: {
    type: Object,
    required: true
  },
  sysConfig: {
    type: Object,
    default: () => ({ ...DEFAULT_SERVER_CARD_CONFIG })
  },
  to: {
    type: String,
    default: ''
  }
})

const {
  trans,
  currentTime,
  regionCode,
  isOnline,
  cpuPercent,
  cpuCores,
  ramPercent,
  diskPercent,
  trafficLimitSummary,
  getUsageColor,
  tagList,
  tagColorClass,
  hasPublicIPv4,
  hasPublicIPv6,
  tcpConn,
  udpConn,
  totalRxMonthly,
  totalTxMonthly,
  priceText,
  loadAvg,
  ramUsageText,
  diskUsageText,
  isExpired,
  expireText,
  isPingValid,
  getPingColor,
  getLossColor,
  formatPingValue,
  formatLossValue,
  pingList,
  hasPingData,
  threeNetDetails,
  hasThreeNetDetails,
  threeNetPanelCount,
  getPublicAssetUrl,
  formatBytes
} = useServerCardData(props)

// 18 段分段进度：返回每格的不透明度系数（0=空轨，1=满色，小数=末格柔化）
const segFill = (percent) => {
  const exact = (Math.max(0, Math.min(100, Number(percent) || 0)) / 100) * 18
  const full = Math.floor(exact)
  const frac = exact - full
  return Array.from({ length: 18 }, (_, i) => {
    if (i < full) return 1
    if (i === full && frac > 0) return Math.max(0.3, frac)
    return 0
  })
}

const loadPercent = computed(() => {
  const cores = cpuCores.value > 0 ? cpuCores.value : 1
  return Math.max(0, Math.min(100, (loadAvg.value[0] / cores) * 100))
})

const gridCells = computed(() => [
  {
    key: 'cpu',
    label: 'CPU',
    value: cpuPercent.value.toFixed(2),
    unit: '%',
    sub: cpuCores.value ? `${cpuCores.value} ${trans.value.coresUnit || 'Cores'}` : '--',
    percent: cpuPercent.value,
    color: 'var(--rc-blue)',
    segs: segFill(cpuPercent.value)
  },
  {
    key: 'ram',
    label: trans.value.ram,
    value: ramPercent.value.toFixed(2),
    unit: '%',
    sub: ramUsageText.value,
    percent: ramPercent.value,
    color: 'var(--rc-purple)',
    segs: segFill(ramPercent.value)
  },
  {
    key: 'disk',
    label: trans.value.disk,
    value: diskPercent.value.toFixed(2),
    unit: '%',
    sub: diskUsageText.value,
    percent: diskPercent.value,
    color: 'var(--rc-orange)',
    segs: segFill(diskPercent.value)
  },
  {
    key: 'load',
    label: trans.value.loadShort,
    value: loadAvg.value[0].toFixed(2),
    unit: '',
    sub: loadAvg.value.map(v => v.toFixed(2)).join(' / '),
    percent: loadPercent.value,
    color: getUsageColor(loadPercent.value),
    segs: segFill(loadPercent.value)
  }
])

// formatBytes 输出形如 "0.86 KB"，拆成大数字 + 小单位；负数钳 0，速率补 /s
const splitSpeed = (speed) => {
  const text = formatBytes(Math.max(0, Number(speed) || 0))
  const idx = text.lastIndexOf(' ')
  return idx > 0
    ? { value: text.slice(0, idx), unit: text.slice(idx + 1) + '/s' }
    : { value: text, unit: '/s' }
}

// 参考图口径：上行=出站速率，下行=入站速率
const upSpeed = computed(() => splitSpeed(props.server.net_out_speed))
const downSpeed = computed(() => splitSpeed(props.server.net_in_speed))

const quotaInfo = computed(() => {
  const summary = trafficLimitSummary.value
  if (!summary) return null
  const usedBytes = Math.max(0, summary.usedBytes)
  const remainingBytes = Math.max(0, summary.limitBytes - usedBytes)
  const resetDay = Number.parseInt(props.server.reset_day, 10)
  const now = new Date(currentTime.value)
  let daysElapsed = 0
  if (Number.isFinite(now.getTime())) {
    if (Number.isInteger(resetDay) && resetDay >= 1 && resetDay <= 31) {
      // 按节点配置的流量重置日推算当前账期已过天数（UTC+0，短月夹取，与探针口径一致）
      const utcDaysInMonth = (y, m) => new Date(Date.UTC(y, m + 1, 0)).getUTCDate()
      const y = now.getUTCFullYear()
      const m = now.getUTCMonth()
      let cycleMs = Date.UTC(y, m, Math.min(resetDay, utcDaysInMonth(y, m)))
      if (cycleMs > now.getTime()) {
        const py = m === 0 ? y - 1 : y
        const pm = m === 0 ? 11 : m - 1
        cycleMs = Date.UTC(py, pm, Math.min(resetDay, utcDaysInMonth(py, pm)))
      }
      daysElapsed = Math.max(1, Math.floor((now.getTime() - cycleMs) / 86400000) + 1)
    } else if (Number.isInteger(resetDay) && resetDay === 0) {
      // 0 = 不自动重置，无账期概念，不做预估
      daysElapsed = 0
    } else {
      // 未配置或非法值：按自然月 1 日起算（UTC 口径与探针一致）
      daysElapsed = now.getUTCDate()
    }
  }
  const dailyAvg = daysElapsed > 0 ? usedBytes / daysElapsed : 0
  const estimateDays = dailyAvg > 0 ? Math.floor(remainingBytes / dailyAvg) : null
  return {
    usedText: formatBytes(usedBytes),
    limitText: formatBytes(summary.limitBytes),
    remainingText: formatBytes(remainingBytes),
    estimateText: estimateDays !== null
      ? `≈${estimateDays} ${trans.value.days || 'd'}`
      : '--',
    percent: Math.max(0, Math.min(100, summary.percent)),
    segs: segFill(summary.percent)
  }
})

// 参考图延迟配色：<100 绿 / 100-160 黄绿 / 160-250 琥珀 / ≥250 红
const refPingColor = (ping) => {
  if (!isPingValid(ping)) return 'var(--rc-red)'
  const v = Number(ping)
  if (v < 100) return 'var(--rc-lat-green)'
  if (v < 160) return 'var(--rc-lime)'
  if (v < 250) return 'var(--rc-amber)'
  return 'var(--rc-red)'
}

// 参考图丢包配色：0% 绿 / 低丢包黄绿 / 高丢包红
const refLossColor = (loss) => {
  if (loss === null || loss === undefined || loss === false) return 'var(--rc-track-sm)'
  const v = Number(loss)
  if (!Number.isFinite(v) || v < 0) return 'var(--rc-track-sm)'
  if (v <= 0) return 'var(--rc-lat-green)'
  if (v < 20) return 'var(--rc-lime)'
  return 'var(--rc-red)'
}

// 延迟点阵单元格配色：区分「无样本（空轨）」与「探测失败/超时（红）」
const pingCellColor = (p) => {
  if (!p) return ''
  const ping = p.ping
  const loss = p.loss
  if (ping === false) return 'var(--rc-red)'
  if (ping === null || ping === undefined) {
    // 无延迟样本：也无丢包样本 → 空轨；有丢包记录 → 探测失败
    return (loss === null || loss === undefined) ? '' : 'var(--rc-red)'
  }
  return refPingColor(ping)
}

const lossCellColor = (p) => {
  if (!p) return ''
  const loss = p.loss
  if (loss === false) return 'var(--rc-red)'
  if (loss === null || loss === undefined) return ''
  return refLossColor(loss)
}

// 三网延迟行：label + 最新延迟（着色）+ 丢包率（着色）+ 双段历史点阵（补齐 20 格）
const LAT_CELL_COUNT = 20
const latencyRows = computed(() => threeNetDetails.value.map(row => {
  const pingValid = isPingValid(row.latestPing)
  const pingNum = pingValid ? Math.round(Number(row.latestPing)) : null
  // averageLoss 无样本时为 null（Number(null)===0 会误判为 0.0%），须显式判空
  const lossRaw = row.averageLoss
  const lossNum = (lossRaw !== null && lossRaw !== undefined && lossRaw !== false) ? Number(lossRaw) : NaN
  const hasLoss = Number.isFinite(lossNum) && lossNum >= 0
  const recent = Array.isArray(row.points) ? row.points.slice(-LAT_CELL_COUNT) : []
  const pad = Math.max(0, LAT_CELL_COUNT - recent.length)
  return {
    key: row.key,
    label: row.label,
    pingValue: pingValid ? pingNum : trans.value.timeout,
    pingUnit: pingValid ? 'ms' : '',
    pingColor: refPingColor(row.latestPing),
    lossValue: hasLoss ? lossNum.toFixed(1) : '--',
    hasLoss,
    lossColor: hasLoss ? refLossColor(lossRaw) : 'var(--rc-text-3)',
    pingCells: [...Array(pad).fill(''), ...recent.map(pingCellColor)],
    lossCells: [...Array(pad).fill(''), ...recent.map(lossCellColor)]
  }
}))

// 页脚在线时长：参考图口径只显示天数
const uptimeDays = computed(() => {
  const bt = props.server.boot_time
  if (!bt) return null
  let bootMs = null
  if (typeof bt === 'string' && !/^\d+$/.test(bt)) {
    const parsed = new Date(bt)
    if (!Number.isNaN(parsed.getTime())) bootMs = parsed.getTime()
  } else {
    const ts = Number.parseInt(bt)
    if (Number.isFinite(ts) && ts > 0) bootMs = ts < 1000000000000 ? ts * 1000 : ts
  }
  if (!bootMs) return null
  const diff = currentTime.value - bootMs
  if (diff < 0) return null
  return Math.floor(diff / 86400000)
})
</script>
