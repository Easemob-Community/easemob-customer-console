<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { ElMessage, ElMessageBox } from 'element-plus'
import request from '@/api/request'

interface Vip {
  id: number
  userId: string
  teamId: number
  teamName: string
  groupId: string
  status: number
  createTime: string
}

const vips = ref<Vip[]>([])
const teams = ref<any[]>([])
const loading = ref(false)

const dialogVisible = ref(false)
const form = ref({ userId: '', teamId: null as number | null })

async function load() {
  loading.value = true
  try {
    const [r1, r2] = await Promise.all([
      request.get('/admin/vip/list'),
      request.get('/admin/team/list')
    ])
    if (r1.code === 0) vips.value = r1.data || []
    if (r2.code === 0) teams.value = r2.data || []
  } finally {
    loading.value = false
  }
}

function openMark() {
  form.value = { userId: '', teamId: null }
  dialogVisible.value = true
}

async function mark() {
  if (!form.value.userId || !form.value.teamId) {
    ElMessage.warning('请填写客户ID并选择服务团队')
    return
  }
  const res = await request.post('/admin/vip/mark', form.value)
  if (res.code === 0) {
    ElMessage.success('已标记为专属客户')
    dialogVisible.value = false
    load()
  } else {
    ElMessage.error(res.msg || '标记失败')
  }
}

async function unmark(row: Vip) {
  await ElMessageBox.confirm(`确定取消「${row.userId}」的专属服务吗？`, '取消确认', { type: 'warning' })
  const res = await request.delete(`/admin/vip/${row.userId}`)
  if (res.code === 0) {
    ElMessage.success('已取消')
    load()
  } else {
    ElMessage.error(res.msg || '取消失败')
  }
}

onMounted(load)
</script>

<template>
  <div>
    <h3>专属客户</h3>
    <div style="margin-bottom: 12px">
      <el-button type="primary" @click="openMark">标记专属客户</el-button>
    </div>
    <el-table v-loading="loading" :data="vips" border>
      <el-table-column prop="userId" label="客户ID" />
      <el-table-column prop="teamName" label="服务团队" />
      <el-table-column prop="groupId" label="固定支持群" />
      <el-table-column prop="createTime" label="绑定时间" width="180" />
      <el-table-column label="操作" width="120">
        <template #default="{ row }">
          <el-button link type="danger" @click="unmark(row)">取消专属</el-button>
        </template>
      </el-table-column>
    </el-table>

    <el-dialog v-model="dialogVisible" title="标记专属客户" width="440px">
      <el-form :model="form" label-width="90px">
        <el-form-item label="客户ID" required>
          <el-input v-model="form.userId" placeholder="访客环信用户ID" />
        </el-form-item>
        <el-form-item label="服务团队" required>
          <el-select v-model="form.teamId" placeholder="选择固定服务团队" style="width: 100%">
            <el-option v-for="t in teams" :key="t.id" :label="t.name" :value="t.id" />
          </el-select>
        </el-form-item>
      </el-form>
      <template #footer>
        <el-button @click="dialogVisible = false">取消</el-button>
        <el-button type="primary" @click="mark">确定</el-button>
      </template>
    </el-dialog>
  </div>
</template>
