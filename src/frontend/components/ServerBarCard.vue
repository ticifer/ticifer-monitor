<template>
  <router-link :to="to" class="server-card server-card-rich" :data-region="regionCode">
    <div class="rich-header">
      <div class="server-identity">
        <span v-if="regionCode && regionCode !== 'xx'" class="country-os-icons">
          <img class="flag-img" :src="getPublicAssetUrl('flags/' + regionCode + '.svg')" :alt="regionCode">
          <OsIcon :os="server.os" />
        </span>
        <span v-else class="country-os-icons">
          <span class="flag-fallback">🏳️</span>
          <OsIcon :os="server.os" />
        </span>
        <span class="server-name">{{ server.name }}</span>
      </div>
      <span v-if="sysConfig.show_price && priceText" class="rich-price-badge">💰 {{ priceText }}</span>
    </div>

    <div class="rich-badges-row">
      <div class="card-badges">
        <span v-for="(tag, index) in tagList" :key="tag" :class="['badge', 'badge-tag', tagColorClass(index)]">{{ tag }}</span>
        <span v-if="hasPublicIPv4 && hasPublicIPv6" class="badge badge-v4-v6">IPv4/6</span>
        <template v-else>
          <span v-if="hasPublicIPv4" class="badge badge-v4">IPv4</span>
          <span v-if="hasPublicIPv6" class="badge badge-v6">IPv6</span>
        </template>
      </div>
      <span class="status-label" :style="{ color: statusColor, borderColor: statusColor }">{{ statusText }}</span>
    </div>

    <div class="rich-grid">
      <div class="rich-cell">
        <div class="rich-cell-head">
          <span class="rich-cell-label">CPU</span>
          <span class="rich-cell-value">{{ cpuPercent.toFixed(1) }}%</span>
        </div>
        <div class="rich-cell-sub">{{ cpuCores ? cpuCores + 'C' : '--' }}</div>
        <div class="dots-bar">
          <div class="dots-bar-fill" :style="dotsStyle(cpuPercent, getUsageColor(cpuPercent))"></div>
        </div>
      </div>
      <div class="rich-cell">
        <div class="rich-cell-head">
          <span class="rich-cell-label">RAM</span>
          <span class="rich-cell-value">{{ ramPercent.toFixed(1) }}%</span>
        </div>
        <div class="rich-cell-sub">{{ ramUsageText }}</div>
        <div class="dots-bar">
          <div class="dots-bar-fill" :style="dotsStyle(ramPercent, getUsageColor(ramPercent))"></div>
        </div>
      </div>
      <div class="rich-cell">
        <div class="rich-cell-head">
          <span class="rich-cell-label">DISK</span>
          <span class="rich-cell-value">{{ diskPercent.toFixed(1) }}%</span>
        </div>
        <div class="rich-cell-sub">{{ diskUsageText }}</div>
        <div class="dots-bar">
          <div class="dots-bar-fill" :style="dotsStyle(diskPercent, getUsageColor(diskPercent))"></div>
        </div>
      </div>
      <div class="rich-cell">
        <div class="rich-cell-head">
          <span class="rich-cell-label">{{ trans.traffic }}</span>
          <span v-if="sysConfig.show_tf && trafficLimitSummary" class="rich-cell-value">{{ Math.min(100, trafficUsagePercent).toFixed(1) }}%</span>
          <span v-else-if="sysConfig.show_tf" class="rich-cell-value">∞</span>
        </div>
        <div class="rich-cell-sub">
          <template v-if="sysConfig.show_tf && trafficLimitSummary">{{ trafficLimitText }}</template>
          <template v-else-if="sysConfig.show_tf">∞</template>
          <template v-else>↓ {{ totalRxMonthly }} ↑ {{ totalTxMonthly }}</template>
        </div>
        <div class="dots-bar" v-if="sysConfig.show_tf && trafficLimitSummary">
          <div class="dots-bar-fill" :style="dotsStyle(trafficUsagePercent, getUsageColor(trafficUsagePercent))"></div>
        </div>
        <div class="dots-bar dots-bar-rainbow" v-else-if="sysConfig.show_tf">
          <div class="dots-bar-fill"></div>
        </div>
      </div>
    </div>

    <div class="rich-speed-row">
      <div class="rich-speed-item">
        <div class="rich-speed-label"><span class="net-down">▼</span> {{ trans.rx }}</div>
        <div class="rich-speed-num net-down">{{ downSpeed.value }}<span class="rich-speed-unit">{{ downSpeed.unit }}</span></div>
      </div>
      <div class="rich-speed-item">
        <div class="rich-speed-label"><span class="net-up">▲</span> {{ trans.tx }}</div>
        <div class="rich-speed-num net-up">{{ upSpeed.value }}<span class="rich-speed-unit">{{ upSpeed.unit }}</span></div>
      </div>
      <div class="rich-speed-item rich-speed-load">
        <div class="rich-speed-label">LOAD</div>
        <div class="rich-speed-load-num">{{ loadAvg.map(v => v.toFixed(2)).join(' / ') }}</div>
      </div>
    </div>

    <div class="rich-quota" v-if="sysConfig.show_tf && quotaInfo">
      <div class="rich-quota-head">
        <span class="rich-quota-left">📦 {{ quotaInfo.remainingText }} · {{ quotaInfo.estimateText }}</span>
        <span class="rich-quota-right">{{ quotaInfo.usedText }} / {{ quotaInfo.limitText }}</span>
      </div>
      <div class="dots-bar">
        <div class="dots-bar-fill" :style="dotsStyle(quotaInfo.percent, getUsageColor(quotaInfo.percent))"></div>
      </div>
    </div>

    <div class="rich-flow-row">
      <span class="net-down">↓ {{ trans.monthlyTraffic }} {{ totalRxMonthly }}</span>
      <span class="net-up">↑ {{ trans.monthlyTraffic }} {{ totalTxMonthly }}</span>
    </div>

    <div class="rich-conn-row">
      <span>TCP <b>{{ tcpConn }}</b></span>
      <span>UDP <b>{{ udpConn }}</b></span>
      <span v-if="uptimeText !== 'N/A'" class="rich-conn-uptime">⏱ {{ uptimeText }}</span>
    </div>

    <ServerLatencyPanel
      :show-three-net-details="sysConfig.show_three_net_details"
      :has-three-net-details="hasThreeNetDetails"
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

    <div class="rich-footer-row" v-if="sysConfig.show_expire && server.expire_date">
      <span class="card-meta-item card-meta-expire rich-footer-expire" :class="{ 'expired': isExpired }">📅 {{ expireText }}<span v-if="expireDateTitle" class="card-meta-tooltip">{{ expireDateTitle }}</span></span>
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
  statusColor,
  statusText,
  cpuPercent,
  cpuCores,
  ramPercent,
  diskPercent,
  trafficLimitSummary,
  trafficUsagePercent,
  trafficLimitText,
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
  expireDateTitle,
  loadAvg,
  uptimeText,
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

const splitSpeed = (speed) => {
  const text = formatBytes(Math.max(0, Number(speed) || 0))
  const idx = text.lastIndexOf(' ')
  return idx > 0
    ? { value: text.slice(0, idx), unit: text.slice(idx + 1) + '/s' }
    : { value: text, unit: '/s' }
}

const downSpeed = computed(() => splitSpeed(props.server.net_in_speed))
const upSpeed = computed(() => splitSpeed(props.server.net_out_speed))

const dotsStyle = (percent, color) => ({
  width: Math.max(0, Math.min(100, Number(percent) || 0)) + '%',
  '--dot-color': color
})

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
      // 未配置或非法值：按自然月 1 日起算
      daysElapsed = now.getDate()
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
    percent: Math.min(100, summary.percent)
  }
})
</script>
