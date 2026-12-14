<template>
  <section class="om" :class="mode === 'full' ? 'om--full' : 'om--card'">
    <header class="om-hd">
      <b class="om-title">{{ mode === 'full' ? '世界订单分布' : '订单分布' }}</b>
      <span class="om-sub">按目的国家 · {{ rangeText }}</span>
      <div class="om-ctl">
        <select class="om-sel" v-model="region">
          <option v-for="r in regions" :key="r" :value="r">{{ r }}</option>
        </select>
        <div class="om-seg">
          <button v-for="t in types" :key="t.v" :class="{ on: type === t.v }" @click="type = t.v">{{ t.t }}</button>
        </div>
        <div class="om-seg">
          <button v-for="d in days" :key="d.v" :class="{ on: period === d.v }" @click="period = d.v">{{ d.t }}</button>
        </div>
        <button v-if="mode === 'card'" class="om-fs" title="全屏查看" @click="$emit('expand')">
          <svg viewBox="0 0 20 20" fill="none" stroke="currentColor" stroke-width="1.6"
               stroke-linecap="round" stroke-linejoin="round">
            <path d="M13.75 2.5h3.75v3.75M17.5 13.75v3.75h-3.75M6.25 17.5H2.5v-3.75M2.5 6.25V2.5h3.75"/>
          </svg>
        </button>
      </div>
    </header>

    <div class="om-body">
      <div ref="chartEl" class="om-chart"></div>

      <div v-if="mode === 'card'" class="om-rank" :class="{ hide: !showRank }">
        <div class="om-rank-hd">
          <b>总订单量：{{ fmt(total) }}</b>
          <span class="sp"></span>
          <a @click="showRank = !showRank">{{ showRank ? '隐藏' : '显示' }}</a>
        </div>
        <div v-show="showRank" class="om-rank-list">
          <div class="om-row" v-for="(r, i) in top" :key="r.en">
            <i :class="i < 2 ? 'r' + (i + 1) : ''">{{ i + 1 }}</i>
            <span class="nm" :title="r.cn + ' · ' + r.rg">{{ r.cn }}</span>
            <b>{{ fmt(r.orders) }}</b>
            <em>{{ pct(r.orders) }}</em>
          </div>
        </div>
      </div>

      <aside v-else class="om-side">
        <div class="om-side-hd"><b>订单概况</b><span>{{ rangeText }}</span></div>
        <div class="om-kpis">
          <div class="om-kpi"><span>总订单量</span><b>{{ fmt(total) }}<em>单</em></b></div>
          <div class="om-kpi"><span>订单金额</span><b>¥{{ fmt(totalAmount) }}</b></div>
          <div class="om-kpi"><span>覆盖国家</span><b>{{ rows.length }}<em>个</em></b></div>
          <div class="om-kpi"><span>平均客单</span><b>¥{{ fmt(total ? Math.round(totalAmount / total) : 0) }}</b></div>
        </div>
        <div class="om-sec">大区分布</div>
        <div class="om-rgrow" v-for="g in regionRows" :key="g.name">
          <span class="nm">{{ g.name }}</span>
          <span class="bar"><i :style="{ width: Math.max(2, g.share) + '%' }"></i></span>
          <b>{{ fmt(g.orders) }}</b><em>{{ g.share.toFixed(1) }}%</em>
        </div>
        <div class="om-sec">国家 TOP 10</div>
        <div class="om-row" v-for="(r, i) in top" :key="'t' + r.en">
          <i :class="i < 2 ? 'r' + (i + 1) : ''">{{ i + 1 }}</i>
          <span class="nm">{{ r.cn }}</span><b>{{ fmt(r.orders) }}</b><em>{{ pct(r.orders) }}</em>
        </div>
      </aside>
    </div>
  </section>
</template>

<script>
import * as echarts from 'echarts'

/* 颜色取自设计稿：订单越多越深，没有订单纯白 */
const COLORS = ['#EA8846', '#E8AD85', '#EFC4A7', '#F5DBCA', '#FBF3EE']
const REGIONS = ['全部大区', '北美', '欧洲', '东亚', '东南亚', '南亚', '中东', '南美', '大洋洲', '非洲']

export default {
  name: 'OrderMap',
  props: {
    /* [{ en, cn, rg, orders, amount, refunds, refundAmount }] —— 按目的国，30 天口径 */
    data: { type: Array, default: () => [] },
    /* 世界 GeoJSON（FeatureCollection，properties.name 用英文名与 data.en 对齐） */
    geo: { type: Object, default: null },
    mode: { type: String, default: 'card' },       // card 缩略图 / full 整页
    center: { type: Array, default: null },        // 卡片默认 [15, 50]
    zoom: { type: Number, default: null }          // 卡片默认 3
  },
  emits: ['expand'],
  data() {
    return {
      region: '全部大区',
      type: 'sale',
      period: 30,
      showRank: true,
      chart: null,
      regions: REGIONS,
      types: [{ v: 'sale', t: '销售' }, { v: 'ref', t: '退货' }],
      days: [{ v: 7, t: '7 天' }, { v: 14, t: '14 天' }, { v: 28, t: '28 天' }]
    }
  },
  computed: {
    rangeText() { return this.period >= 30 ? '本月' : `近 ${this.period} 天` },
    /* 当前筛选下的国家行（7/14/28 天按 30 天比例折算，口径与顶部页签一致） */
    rows() {
      const k = this.period / 30
      const out = []
      this.data.forEach((c) => {
        if (this.region !== '全部大区' && c.rg !== this.region) return
        const orders = Math.round((this.type === 'ref' ? c.refunds : c.orders) * k)
        const amount = Math.round((this.type === 'ref' ? c.refundAmount : c.amount) * k)
        if (!orders) return
        out.push({ ...c, orders, amount })
      })
      return out.sort((a, b) => b.orders - a.orders)
    },
    total() { return this.rows.reduce((a, r) => a + r.orders, 0) },
    totalAmount() { return this.rows.reduce((a, r) => a + r.amount, 0) },
    top() { return this.rows.slice(0, this.mode === 'full' ? 10 : 5) },
    regionRows() {
      const m = {}
      this.rows.forEach((r) => {
        m[r.rg] = m[r.rg] || { name: r.rg, orders: 0, amount: 0 }
        m[r.rg].orders += r.orders
        m[r.rg].amount += r.amount
      })
      return Object.values(m)
        .sort((a, b) => b.orders - a.orders)
        .map((g) => ({ ...g, share: this.total ? (g.orders / this.total) * 100 : 0 }))
    }
  },
  watch: {
    rows() { this.render() },
    mode() { this.resize(); this.render() }
  },
  mounted() {
    if (this.geo) echarts.registerMap('world', this.geo)
    const el = this.$refs.chartEl || this.$el.querySelector('.om-chart')
    this.chart = echarts.init(el)
    this.render()
    this._onResize = () => this.resize()
    window.addEventListener('resize', this._onResize)
  },
  beforeUnmount() {
    window.removeEventListener('resize', this._onResize)
    if (this.chart) this.chart.dispose()
  },
  methods: {
    fmt(n) { return (n == null ? 0 : n).toLocaleString('zh-CN') },
    pct(o) { return this.total ? `${(o / this.total * 100).toFixed(1)}%` : '0.0%' },
    resize() { if (this.chart) this.chart.resize() },
    /* 数量分档：按当前最大值取 5 档，颜色与设计稿一致 */
    pieces() {
      const max = Math.max(1, ...this.rows.map((r) => r.orders))
      return [
        { min: max * 0.6, color: COLORS[0] },
        { min: max * 0.34, max: max * 0.6, color: COLORS[1] },
        { min: max * 0.16, max: max * 0.34, color: COLORS[2] },
        { min: max * 0.05, max: max * 0.16, color: COLORS[3] },
        { min: 1, max: max * 0.05, color: COLORS[4] }
      ]
    },
    render() {
      if (!this.chart) return
      const isFull = this.mode === 'full'
      const byName = {}
      this.rows.forEach((r) => { byName[r.en] = r })
      this.chart.setOption({
        backgroundColor: 'transparent',
        tooltip: {
          trigger: 'item',
          backgroundColor: 'rgba(28,31,36,.95)',
          borderWidth: 0,
          padding: [8, 10],
          textStyle: { color: '#fff', fontSize: 12 },
          formatter: (p) => {
            const r = byName[p.name]
            const orders = r ? r.orders : 0
            const amount = r ? r.amount : 0
            return `<b style="font-size:12.5px">${(r && r.cn) || p.name}</b>` +
              `<span style="color:rgba(255,255,255,.55);font-size:10.5px;margin-left:6px">${(r && r.rg) || ''}</span>` +
              `<div style="display:flex;justify-content:space-between;gap:18px;color:rgba(255,255,255,.62)">` +
              `<span>订单量</span><span style="color:#fff">${this.fmt(orders)} 单</span></div>` +
              `<div style="display:flex;justify-content:space-between;gap:18px;color:rgba(255,255,255,.62)">` +
              `<span>订单金额</span><span style="color:#fff">¥${this.fmt(amount)}</span></div>` +
              `<div style="display:flex;justify-content:space-between;gap:18px;color:rgba(255,255,255,.62)">` +
              `<span>占比</span><span style="color:#fff">${this.pct(orders)}</span></div>`
          }
        },
        visualMap: {
          type: 'continuous',
          min: 1,
          max: Math.max(1, ...this.rows.map((r) => r.orders)),
          inRange: { color: [COLORS[4], COLORS[3], COLORS[2], COLORS[1], COLORS[0]] },
          calculable: false,
          left: 14,
          top: 16,
          itemWidth: 11,
          itemHeight: 96,
          text: [String(Math.max(1, ...this.rows.map((r) => r.orders))), '0'],
          textStyle: { color: '#8A8F99', fontSize: 10.5 }
        },
        series: [{
          type: 'map',
          map: 'world',
          roam: isFull,
          center: this.center || (isFull ? [10, 26] : [15, 50]),
          zoom: this.zoom || (isFull ? 1.15 : 4.2),   // 缩略图 4.2：容器较宽时约等于设计稿的欧洲视野（3~5 可调）
          selectedMode: false,
          itemStyle: { areaColor: '#FFFFFF', borderColor: '#DDE1E6', borderWidth: 0.8 },
          emphasis: {
            label: { show: false },
            itemStyle: { areaColor: '#F0994F', borderColor: '#C05A18', borderWidth: 1.2 }
          },
          data: this.rows.map((r) => ({ name: r.en, value: r.orders }))
        }]
      }, true)
    }
  }
}
</script>

<style scoped>
.om { display: flex; flex-direction: column; min-width: 0; height: 100%; }
.om-hd { display: flex; align-items: center; gap: 10px; height: 46px; padding: 0 12px;
  border-bottom: 1px solid #F0F1F3; flex: 0 0 auto; }
.om-title { font-size: 14px; font-weight: 600; color: #23262B; white-space: nowrap; }
.om-sub { font-size: 11.5px; color: #A6ABB3; white-space: nowrap; }
.om-ctl { display: flex; align-items: center; gap: 8px; margin-left: auto; flex: 0 0 auto; }
.om-sel { height: 28px; padding: 0 26px 0 10px; border: 1px solid #E3E6EA; border-radius: 6px;
  background: #fff; font: inherit; font-size: 12px; color: #3E4249; appearance: none; cursor: pointer;
  background-image: linear-gradient(45deg, transparent 50%, #9AA0A8 50%),
                    linear-gradient(135deg, #9AA0A8 50%, transparent 50%);
  background-position: calc(100% - 14px) 12px, calc(100% - 9px) 12px;
  background-size: 5px 5px, 5px 5px; background-repeat: no-repeat; }
.om-seg { display: inline-flex; align-items: center; height: 28px; padding: 2px; border-radius: 6px; background: #F4F5F7; }
.om-seg button { height: 24px; padding: 0 9px; border: 0; border-radius: 4px; background: none;
  font: inherit; font-size: 12px; color: #8A8F99; cursor: pointer; white-space: nowrap; }
.om-seg button.on { background: #fff; color: #23262B; font-weight: 600; box-shadow: 0 1px 2px rgba(20, 23, 28, .08); }
.om-fs { width: 28px; height: 28px; border: 1px solid #E3E6EA; border-radius: 6px; background: #fff;
  color: #8A8F99; display: inline-flex; align-items: center; justify-content: center; cursor: pointer; }
.om-fs:hover { color: #1B6392; border-color: #CBD5DD; }
.om-fs svg { width: 14px; height: 14px; }
.om-body { position: relative; flex: 1; min-height: 0; border-radius: 6px; background: #F6F7F9; overflow: hidden; }
.om--card .om-body { margin: 0 12px 12px; }
.om-chart { width: 100%; height: 100%; }
.om-rank { position: absolute; right: 10px; top: 10px; width: 250px; max-height: calc(100% - 20px);
  background: #fff; border-radius: 8px; box-shadow: 0 8px 24px -10px rgba(20, 23, 28, .3); padding: 11px 13px; }
.om-rank.hide { padding-bottom: 11px; }
.om-rank-hd { display: flex; align-items: center; gap: 8px; font-size: 13px; font-weight: 600;
  color: #23262B; margin-bottom: 6px; }
.om-rank-hd .sp { flex: 1; }
.om-rank-hd a { font-size: 11.5px; font-weight: 400; color: #8A8F99; cursor: pointer; }
.om-row { display: grid; grid-template-columns: 16px minmax(0, 1fr) 44px 44px; align-items: center;
  height: 28px; font-size: 12px; color: #5C6169; }
.om-row i { font-style: normal; color: #B4B8BE; font-variant-numeric: tabular-nums; }
.om-row i.r1, .om-row i.r2 { color: #F0994F; font-weight: 600; }
.om-row .nm { overflow: hidden; text-overflow: ellipsis; white-space: nowrap; color: #23262B; }
.om-row b { text-align: right; font-weight: 500; color: #23262B; font-variant-numeric: tabular-nums; }
.om-row em { font-style: normal; text-align: right; color: #A6ABB3; font-variant-numeric: tabular-nums; }
.om-side { position: absolute; right: 12px; top: 12px; bottom: 12px; width: 300px; background: #fff;
  border-radius: 8px; box-shadow: 0 8px 24px -10px rgba(20, 23, 28, .3); padding: 14px 16px;
  overflow: auto; }
.om-side-hd { display: flex; align-items: baseline; gap: 8px; }
.om-side-hd b { font-size: 14px; font-weight: 600; color: #23262B; }
.om-side-hd span { font-size: 11.5px; color: #A6ABB3; }
.om-kpis { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin: 12px 0 4px; }
.om-kpi { background: #FAFAFB; border: 1px solid #F1F2F4; border-radius: 6px; padding: 8px 10px; }
.om-kpi span { display: block; font-size: 11px; color: #A6ABB3; }
.om-kpi b { display: block; margin-top: 3px; font-size: 16px; font-weight: 600; color: #23262B;
  font-variant-numeric: tabular-nums; }
.om-kpi b em { font-style: normal; font-size: 11px; font-weight: 400; color: #A6ABB3; margin-left: 2px; }
.om-sec { display: flex; align-items: center; gap: 8px; margin: 16px 0 8px; font-size: 12.5px;
  font-weight: 600; color: #23262B; }
.om-sec::after { content: ""; flex: 1; height: 1px; background: #F0F1F3; }
.om-rgrow { display: grid; grid-template-columns: 58px minmax(0, 1fr) 46px 44px; align-items: center;
  gap: 8px; height: 26px; font-size: 12px; color: #5C6169; }
.om-rgrow .bar { display: block; height: 6px; border-radius: 3px; background: #F2F3F5; overflow: hidden; }
.om-rgrow .bar i { display: block; height: 100%; border-radius: 3px; background: linear-gradient(90deg, #F7C9A8, #E8AD85); }
.om-rgrow b { text-align: right; font-weight: 500; color: #23262B; font-variant-numeric: tabular-nums; }
.om-rgrow em { font-style: normal; text-align: right; color: #A6ABB3; font-variant-numeric: tabular-nums; }
</style>
