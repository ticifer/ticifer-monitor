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
          <span v-if="hasPublicIPv4" class="badge badge-v4">V4</span>
          <span v-if="hasPublicIPv6" class="badge badge-v6">V6</span>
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
          <span v-if="server.traffic_limit" class="rich-cell-value">{{ Math.min(100, trafficUsagePercent).toFixed(1) }}%</span>
          <span v-else class="rich-cell-value">∞</span>
        </div>
        <div class="rich-cell-sub">{{ server.traffic_limit ? trafficLimitText : '∞' }}</div>
        <div class="dots-bar" v-if="server.traffic_limit">
          <div class="dots-bar-fill" :style="dotsStyle(trafficUsagePercent, getUsageColor(trafficUsagePercent))"></div>
        </div>
        <div class="dots-bar dots-bar-rainbow" v-else></div>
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
        <div class="rich-speed-load-num">{{ loadAvg[0].toFixed(2) }} / {{ loadAvg[2].toFixed(2) }}</div>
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

    <div class="server-space"></div>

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
      <span class="rich-footer-expire" :class="{ 'expired': isExpired }">📅 {{ expireText }}</span>
      <span v-if="expireDateTitle" class="card-meta-tooltip">{{ expireDateTitle }}</span>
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
  const text = formatBytes(speed || 0)
  const idx = text.lastIndexOf(' ')
  return idx > 0
    ? { value: text.slice(0, idx), unit: text.slice(idx + 1) }
    : { value: text, unit: '' }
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
  const remainingBytes = Math.max(0, summary.limitBytes - summary.usedBytes)
  const now = new Date(currentTime.value)
  const daysElapsed = Number.isFinite(now.getTime()) ? now.getDate() : 0
  const dailyAvg = daysElapsed > 0 ? summary.usedBytes / daysElapsed : 0
  const estimateDays = dailyAvg > 0 ? Math.floor(remainingBytes / dailyAvg) : null
  return {
    usedText: formatBytes(summary.usedBytes),
    limitText: formatBytes(summary.limitBytes),
    remainingText: formatBytes(remainingBytes),
    estimateText: estimateDays !== null
      ? `≈${estimateDays} ${trans.value.days || 'd'}`
      : '--',
    percent: Math.min(100, summary.percent)
  }
})
</script>
