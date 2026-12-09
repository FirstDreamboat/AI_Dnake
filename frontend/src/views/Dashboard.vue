<template>
  <div class="dashboard">
    <!-- ① 欢迎区 + 快捷入口 -->
    <section class="welcome">
      <div class="welcome-bg" />
      <div class="welcome-content">
        <div class="welcome-text">
          <div class="greeting">{{ greeting }}，{{ displayName }} <span class="wave">👋</span></div>
          <div class="welcome-sub">AI 驱动的测试用例生成平台 · 让需求文档直接变成可执行用例</div>
        </div>
        <div class="quick-actions">
          <el-button class="quick-btn primary" @click="router.push('/projects')">
            <el-icon><FolderOpened /></el-icon><span>需求文档</span>
          </el-button>
          <el-button class="quick-btn accent" @click="router.push('/generate')">
            <el-icon><Lightning /></el-icon><span>开始生成</span>
          </el-button>
          <el-button class="quick-btn" @click="router.push('/tasks')">
            <el-icon><Tickets /></el-icon><span>任务历史</span>
          </el-button>
        </div>
      </div>
    </section>

    <!-- ② 统计卡（可点击 + 迷你趋势） -->
    <el-row :gutter="16" class="stat-row">
      <el-col :span="6" v-for="card in cards" :key="card.label">
        <div class="stat-card" :style="{ '--accent': card.color }" @click="card.route && router.push(card.route)">
          <div class="stat-icon"><el-icon :size="22"><component :is="card.icon" /></el-icon></div>
          <div class="stat-body">
            <div class="stat-value" :style="{ color: card.color }">{{ card.value }}</div>
            <div class="stat-label">{{ card.label }}</div>
          </div>
          <div class="stat-trend" v-if="card.trend !== null && card.trend !== undefined">
            <span :class="card.trend >= 0 ? 'up' : 'down'">{{ card.trend >= 0 ? '↑' : '↓' }} {{ Math.abs(card.trend) }}</span>
            <span>近 7 天</span>
          </div>
          <div class="stat-arrow"><el-icon><ArrowRight /></el-icon></div>
        </div>
      </el-col>
    </el-row>

    <el-row :gutter="16" class="mt16">
      <!-- ③ 效率对比（主角） -->
      <el-col :span="14">
        <div class="panel efficiency">
          <div class="panel-title">
            <span class="title-mark" />AI 与人工效率对比
            <el-tag size="small" type="info" effect="plain" class="title-tag">计入人工校准</el-tag>
          </div>
          <template v-if="efficiencyData">
            <div class="eff-hero">
              <div class="eff-hero-num">{{ efficiencyData.speedup ?? '-' }}<span class="eff-hero-unit">×</span></div>
              <div class="eff-hero-label">综合效率提升（含人工校准）</div>
            </div>
            <div class="eff-bars">
              <div class="eff-bar-row">
                <div class="eff-bar-label">AI 生成+校准</div>
                <div class="eff-bar-track">
                  <div class="eff-bar-fill ai" :style="{ width: aiBarWidth }" />
                </div>
                <div class="eff-bar-value ai-text">{{ efficiencyData.ai_total_seconds_per_case ?? '-' }} 秒/条</div>
              </div>
              <div class="eff-bar-row">
                <div class="eff-bar-label">人工编写</div>
                <div class="eff-bar-track">
                  <div class="eff-bar-fill manual" :style="{ width: '100%' }" />
                </div>
                <div class="eff-bar-value">{{ efficiencyData.manual_baseline?.minutes_per_case ?? '-' }} 分钟/条</div>
              </div>
            </div>
            <div class="eff-breakdown">
              <span>其中：AI 生成 {{ efficiencyData.ai_seconds_per_case ?? '-' }} 秒/条</span>
              <span>人工校准 {{ efficiencyData.calibration_minutes_per_case ?? '-' }} 分钟/条（可标定）</span>
            </div>
            <div class="eff-footnote">
              AI 耗时 = 生成真实计时 + 每条人工核对校准；人工基线为团队实测标定，均可在系统设置调整。
            </div>
          </template>
          <el-empty v-else description="暂无生成任务数据，去「AI 用例生成」创建任务" :image-size="70" />
        </div>
      </el-col>

      <!-- ④ 最近任务 -->
      <el-col :span="10">
        <div class="panel recent">
          <div class="panel-title">
            <span class="title-mark accent" />最近生成任务
            <el-button link type="primary" class="title-more" @click="router.push('/tasks')">全部 →</el-button>
          </div>
          <div v-if="recentTasks.length" class="task-list">
            <div class="task-item" v-for="t in recentTasks" :key="t.id" @click="openTask(t)">
              <div class="task-icon" :class="t.status">
                <el-icon :size="16"><component :is="statusIcon(t.status)" /></el-icon>
              </div>
              <div class="task-main">
                <div class="task-title">{{ t.task_no || ('任务 #' + t.id) }}</div>
                <div class="task-meta">
                  <el-tag :type="statusType(t.status)" size="small" effect="plain">{{ statusLabel(t.status) }}</el-tag>
                  <span v-if="t.status === 'success'">{{ t.total_case || 0 }} 条用例</span>
                  <span v-else-if="t.status === 'failed'" class="task-error">{{ t.error_msg || '生成失败' }}</span>
                  <span v-else>{{ formatTime(t.created_at) }}</span>
                </div>
                <el-progress
                  v-if="t.status === 'running' || t.status === 'pending'"
                  :percentage="t.progress || 0"
                  :stroke-width="5"
                  :show-text="false"
                  class="task-progress"
                />
              </div>
              <div class="task-arrow"><el-icon><ArrowRight /></el-icon></div>
            </div>
          </div>
          <el-empty v-else description="暂无任务，去「AI 用例生成」创建" :image-size="70" />
        </div>
      </el-col>
    </el-row>

    <!-- ⑤ 系统状态（降级为底部细条） -->
    <div class="sysbar" v-if="health">
      <span class="sysbar-label">运行状态</span>
      <span class="sys-item"><i class="dot" :class="health.ollama === 'ok' ? 'ok' : 'bad'" />Ollama {{ health.ollama === 'ok' ? '正常' : '不可用' }}</span>
      <span class="sys-item"><i class="dot" :class="health.database === 'ok' ? 'ok' : 'bad'" />数据库 {{ health.database === 'ok' ? '正常' : '异常' }}</span>
      <span class="sys-item">LLM <code>{{ health.llm_model }}</code></span>
      <span class="sys-item">Embedding <code>{{ health.embedding_model }}</code></span>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed, onMounted, ref } from 'vue'
import { useRouter } from 'vue-router'
import { FolderOpened, Lightning, Tickets, ArrowRight, Document, Files, DataAnalysis, CircleCheck, Clock, WarningFilled, RemoveFilled } from '@element-plus/icons-vue'
import { statsApi, systemApi, generateApi } from '@/api'
import { useUserStore } from '@/stores/user'

const router = useRouter()
const userStore = useUserStore()

const displayName = computed(() => userStore.userInfo?.real_name || userStore.userInfo?.username || '用户')
const greeting = computed(() => {
  const h = new Date().getHours()
  if (h < 6) return '夜深了'
  if (h < 11) return '早上好'
  if (h < 14) return '中午好'
  if (h < 18) return '下午好'
  return '晚上好'
})

const cards = ref<any[]>([
  { label: '项目数', value: 0, color: '#1E2761', icon: FolderOpened, route: '/projects', trend: null },
  { label: '用例总数', value: 0, color: '#0D9488', icon: Files, route: null, trend: null },
  { label: '生成任务', value: 0, color: '#E8A33D', icon: DataAnalysis, route: '/tasks', trend: null },
  { label: '需求文档', value: 0, color: '#5B6FC0', icon: Document, route: '/projects', trend: null },
])
const health = ref<any>(null)
const efficiencyData = ref<any>(null)
const recentTasks = ref<any[]>([])

// AI 耗时条长度 = (生成+校准)/人工耗时比（人工=100%），AI 越快条越短；最低 8% 保证可见
const aiBarWidth = computed(() => {
  const d = efficiencyData.value
  if (d?.ai_total_seconds_per_case === null || d?.ai_total_seconds_per_case === undefined || !d?.manual_baseline?.minutes_per_case) return '8%'
  const aiMin = d.ai_total_seconds_per_case / 60
  const manualMin = d.manual_baseline.minutes_per_case
  const ratio = manualMin ? aiMin / manualMin : 1
  return `${Math.max(8, Math.min(100, ratio * 100))}%`
})

const statusLabel = (s: string) =>
  ({ pending: '待执行', running: '执行中', success: '成功', failed: '失败', cancelled: '已取消' }[s] || s || '-')
const statusType = (s: string) =>
  ({ pending: 'info', running: 'warning', success: 'success', failed: 'danger', cancelled: 'info' }[s] || 'info') as any
const statusIcon = (s: string) =>
  ({ success: CircleCheck, failed: WarningFilled, cancelled: RemoveFilled }[s] || Clock) as any
const formatTime = (t?: string) => (t ? new Date(t).toLocaleString('zh-CN', { hour12: false, month: '2-digit', day: '2-digit', hour: '2-digit', minute: '2-digit' }) : '-')
const openTask = (t: any) => router.push({ path: '/generate', query: { task_id: t.id } })

onMounted(async () => {
  try {
    const canViewStats = userStore.hasPerm('statistics')
    const [overview, trend, healthRes, efficiency, taskRes] = await Promise.all([
      statsApi.overview(),
      statsApi.trend({ days: 7 }).catch(() => null),
      systemApi.health().catch(() => null),
      statsApi.efficiency().catch(() => null),
      generateApi.list({ page: 1, page_size: 5 }).catch(() => null),
    ])
    cards.value[0].value = overview.project_count
    cards.value[1].value = overview.case_count
    cards.value[2].value = overview.task_count
    cards.value[3].value = overview.doc_count
    cards.value[1].route = canViewStats ? '/statistics' : '/tasks'

    // 近 7 天趋势：/stats/trend 返回 { dates, case_counts, script_counts }（登录用户可访问）
    const t: any = trend
    const counts: number[] = Array.isArray(t?.case_counts) ? t.case_counts : []
    cards.value[1].trend = counts.reduce((sum, n) => sum + Number(n || 0), 0)

    health.value = healthRes
    efficiencyData.value = efficiency
    const list: any = taskRes
    recentTasks.value = Array.isArray(list) ? list : list?.items || list?.list || list?.records || []
  } catch {
    // 已由拦截器提示
  }
})
</script>

<style scoped>
.dashboard { padding: 4px 2px 12px; }

/* ① 欢迎区 */
.welcome {
  position: relative;
  overflow: hidden;
  border-radius: 14px;
  margin-bottom: 18px;
  background: #1E2761;
  box-shadow: 0 8px 24px rgba(30, 39, 97, .18);
}
.welcome-bg {
  position: absolute; inset: 0;
  background:
    radial-gradient(circle at 78% 20%, rgba(13, 148, 136, .38), transparent 42%),
    radial-gradient(circle at 95% 100%, rgba(202, 220, 252, .16), transparent 38%);
  pointer-events: none;
}
.welcome-content {
  position: relative;
  display: flex; align-items: center; justify-content: space-between;
  gap: 24px; padding: 28px 32px; flex-wrap: wrap;
}
.greeting { font-size: 26px; font-weight: 700; color: #fff; letter-spacing: .5px; }
.wave { font-size: 22px; }
.welcome-sub { margin-top: 8px; font-size: 13px; color: #CADCFC; }
.quick-actions { display: flex; gap: 12px; flex-wrap: wrap; }
.quick-btn {
  height: 44px; padding: 0 20px; border-radius: 8px; font-weight: 600;
  background: rgba(255,255,255,.12); border: 1px solid rgba(255,255,255,.28); color: #fff;
}
.quick-btn .el-icon { margin-right: 6px; }
.quick-btn:hover { background: rgba(255,255,255,.2); border-color: rgba(255,255,255,.5); color: #fff; }
.quick-btn.primary { background: #0D9488; border-color: #0D9488; }
.quick-btn.primary:hover { background: #0B7A70; border-color: #0B7A70; }
.quick-btn.accent { background: #E8A33D; border-color: #E8A33D; color: #1E2761; }
.quick-btn.accent:hover { background: #d9942e; border-color: #d9942e; color: #1E2761; }

/* 统计卡 */
.stat-row { margin-bottom: 4px; }
.stat-card {
  position: relative; display: flex; align-items: center; gap: 14px;
  padding: 20px 18px; border-radius: 12px; background: #fff;
  border: 1px solid #E8EBF2; cursor: pointer; overflow: hidden;
  transition: transform .18s, box-shadow .18s;
}
.stat-card:hover { transform: translateY(-3px); box-shadow: 0 10px 24px rgba(30,39,97,.12); }
.stat-card::before { content: ''; position: absolute; left: 0; top: 0; bottom: 0; width: 4px; background: var(--accent); }
.stat-icon {
  width: 46px; height: 46px; border-radius: 12px; display: flex; align-items: center; justify-content: center;
  background: #F4F6FB; color: var(--accent); flex-shrink: 0;
}
.stat-body { min-width: 0; }
.stat-value { font-size: 28px; font-weight: 800; line-height: 1.1; }
.stat-label { margin-top: 4px; color: #909399; font-size: 13px; }
.stat-trend { margin-left: auto; display: flex; flex-direction: column; align-items: flex-end; font-size: 11px; color: #909399; }
.stat-trend .up { color: #0D9488; font-weight: 700; }
.stat-trend .down { color: #E8A33D; font-weight: 700; }
.stat-arrow { position: absolute; right: 10px; bottom: 8px; color: #C8CDD9; font-size: 13px; }
.stat-card:hover .stat-arrow { color: var(--accent); }
.mt16 { margin-top: 16px; }

/* 通用面板 */
.panel {
  height: 100%; min-height: 300px; border-radius: 12px; background: #fff;
  border: 1px solid #E8EBF2; padding: 20px 22px;
}
.panel-title {
  display: flex; align-items: center; gap: 8px;
  font-size: 16px; font-weight: 700; color: #1E2761; margin-bottom: 20px;
}
.title-mark { width: 4px; height: 18px; border-radius: 2px; background: #0D9488; }
.title-mark.accent { background: #E8A33D; }
.title-tag { margin-left: 6px; }
.title-more { margin-left: auto; font-size: 13px; }

/* 效率对比 */
.eff-hero { display: flex; align-items: baseline; gap: 12px; margin-bottom: 22px; }
.eff-hero-num { font-size: 60px; font-weight: 800; color: #0D9488; line-height: 1; }
.eff-hero-unit { font-size: 30px; }
.eff-hero-label { color: #5C6579; font-size: 14px; }
.eff-bars { display: flex; flex-direction: column; gap: 18px; }
.eff-bar-row { display: flex; align-items: center; gap: 14px; }
.eff-bar-label { width: 64px; flex-shrink: 0; color: #5C6579; font-size: 13px; }
.eff-bar-track { flex: 1; height: 26px; background: #F4F6FB; border-radius: 6px; overflow: hidden; }
.eff-bar-fill { height: 100%; border-radius: 6px; transition: width .6s ease; }
.eff-bar-fill.ai { background: linear-gradient(90deg, #0D9488, #14B8A6); }
.eff-bar-fill.manual { background: linear-gradient(90deg, #8A93A8, #5C6579); }
.eff-bar-value { width: 88px; flex-shrink: 0; text-align: right; font-size: 12px; font-weight: 600; color: #5C6579; }
.eff-bar-value.ai-text { color: #0D9488; }
.eff-breakdown { display: flex; flex-wrap: wrap; gap: 16px; margin-top: 14px; font-size: 11px; color: #5C6579; }
.eff-breakdown span { background: #F4F6FB; padding: 3px 9px; border-radius: 4px; }
.eff-footnote { margin-top: 14px; font-size: 11px; color: #A0A7B5; }

/* 最近任务 */
.task-list { display: flex; flex-direction: column; }
.task-item {
  display: flex; align-items: center; gap: 12px; padding: 12px 8px;
  border-bottom: 1px solid #F0F2F7; cursor: pointer; border-radius: 8px;
  transition: background .15s;
}
.task-item:last-child { border-bottom: none; }
.task-item:hover { background: #F7F9FC; }
.task-icon {
  width: 34px; height: 34px; border-radius: 50%; display: flex; align-items: center; justify-content: center;
  background: #EEF1F7; color: #5C6579; flex-shrink: 0;
}
.task-icon.success { background: #E3F5F1; color: #0D9488; }
.task-icon.failed { background: #FDECEC; color: #D9534F; }
.task-icon.running { background: #FFF3DF; color: #E8A33D; }
.task-main { flex: 1; min-width: 0; }
.task-title { font-size: 13px; font-weight: 600; color: #20263B; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.task-meta { margin-top: 4px; display: flex; align-items: center; gap: 8px; font-size: 11px; color: #909399; }
.task-error { color: #D9534F; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.task-progress { margin-top: 6px; }
.task-arrow { color: #C8CDD9; font-size: 12px; }

/* 系统状态细条 */
.sysbar {
  display: flex; align-items: center; flex-wrap: wrap; gap: 18px;
  margin-top: 16px; padding: 10px 18px; border-radius: 10px;
  background: #fff; border: 1px solid #E8EBF2; font-size: 12px; color: #5C6579;
}
.sysbar-label { font-weight: 700; color: #1E2761; }
.sys-item { display: flex; align-items: center; gap: 6px; }
.sys-item code { background: #F4F6FB; padding: 2px 6px; border-radius: 4px; font-size: 11px; }
.dot { width: 8px; height: 8px; border-radius: 50%; display: inline-block; }
.dot.ok { background: #0D9488; }
.dot.bad { background: #D9534F; }

@media (max-width: 1200px) {
  .stat-card { padding: 14px; }
  .stat-value { font-size: 22px; }
}
</style>
