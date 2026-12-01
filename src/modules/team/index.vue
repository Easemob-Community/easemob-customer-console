<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { ElMessage, ElMessageBox } from 'element-plus'
import request from '@/api/request'

interface Team {
  id: number
  name: string
  status: number
  createTime: string
}

interface Member {
  agentId: string
  nickname: string
  role: string
}

const teams = ref<Team[]>([])
const agents = ref<any[]>([])
const members = ref<Member[]>([])
const loading = ref(false)

const teamDialogVisible = ref(false)
const teamForm = ref<Partial<Team>>({})

const memberDialogVisible = ref(false)
const currentTeam = ref<Team | null>(null)
const newMemberAgentId = ref('')
const newMemberRole = ref('SUPPORT')

const ROLE_LABEL: Record<string, string> = {
  SUPPORT: '客服',
  TECH: '技术支持',
  AFTERSALE: '售后',
  MANAGER: '客户经理'
}
const roleLabel = (role?: string) => ROLE_LABEL[role || 'SUPPORT'] || role || '客服'

async function load() {
  loading.value = true
  try {
    const [r1, r2] = await Promise.all([
      request.get('/admin/team/list'),
      request.get('/admin/account/agents')
    ])
    if (r1.code === 0) teams.value = r1.data || []
    if (r2.code === 0) agents.value = r2.data || []
  } finally {
    loading.value = false
  }
}

function openCreate() {
  teamForm.value = { name: '' }
  teamDialogVisible.value = true
}

function openEdit(row: Team) {
  teamForm.value = { ...row }
  teamDialogVisible.value = true
}

async function saveTeam() {
  if (!teamForm.value.name) {
    ElMessage.warning('请填写团队名称')
    return
  }
  const res = teamForm.value.id
    ? await request.put(`/admin/team/${teamForm.value.id}`, { name: teamForm.value.name })
    : await request.post('/admin/team', { name: teamForm.value.name })
  if (res.code === 0) {
    ElMessage.success('保存成功')
    teamDialogVisible.value = false
    load()
  } else {
    ElMessage.error(res.msg || '保存失败')
  }
}

async function removeTeam(row: Team) {
  await ElMessageBox.confirm(`确定删除团队「${row.name}」吗？`, '删除确认', { type: 'warning' })
  const res = await request.delete(`/admin/team/${row.id}`)
  if (res.code === 0) {
    ElMessage.success('删除成功')
    load()
  } else {
    ElMessage.error(res.msg || '删除失败')
  }
}

async function openMembers(row: Team) {
  currentTeam.value = row
  newMemberAgentId.value = ''
  newMemberRole.value = 'SUPPORT'
  memberDialogVisible.value = true
  const res = await request.get(`/admin/team/${row.id}/members`)
  members.value = res.code === 0 ? res.data || [] : []
}

async function addMember() {
  if (!currentTeam.value || !newMemberAgentId.value) {
    ElMessage.warning('请选择坐席')
    return
  }
  const res = await request.post(`/admin/team/${currentTeam.value.id}/members`, {
    agentId: newMemberAgentId.value,
    role: newMemberRole.value
  })
  if (res.code === 0) {
    ElMessage.success('添加成功')
    openMembers(currentTeam.value)
  } else {
    ElMessage.error(res.msg || '添加失败')
  }
}

async function removeMember(m: Member) {
  if (!currentTeam.value) return
  const res = await request.delete(`/admin/team/${currentTeam.value.id}/members/${m.agentId}`)
  if (res.code === 0) {
    ElMessage.success('移除成功')
    openMembers(currentTeam.value)
  } else {
    ElMessage.error(res.msg || '移除失败')
  }
}

onMounted(load)
</script>

<template>
  <div>
    <h3>服务团队</h3>
    <div style="margin-bottom: 12px">
      <el-button type="primary" @click="openCreate">新增团队</el-button>
    </div>
    <el-table v-loading="loading" :data="teams" border>
      <el-table-column prop="name" label="团队名称" />
      <el-table-column label="状态" width="90">
        <template #default="{ row }">
          <el-tag :type="row.status === 1 ? 'success' : 'info'">
            {{ row.status === 1 ? '启用' : '禁用' }}
          </el-tag>
        </template>
      </el-table-column>
      <el-table-column prop="createTime" label="创建时间" width="180" />
      <el-table-column label="操作" width="200">
        <template #default="{ row }">
          <el-button link type="primary" @click="openMembers(row)">管理成员</el-button>
          <el-button link type="primary" @click="openEdit(row)">编辑</el-button>
          <el-button link type="danger" @click="removeTeam(row)">删除</el-button>
        </template>
      </el-table-column>
    </el-table>

    <el-dialog v-model="teamDialogVisible" :title="teamForm.id ? '编辑团队' : '新增团队'" width="420px">
      <el-form :model="teamForm" label-width="80px">
        <el-form-item label="团队名称" required>
          <el-input v-model="teamForm.name" />
        </el-form-item>
      </el-form>
      <template #footer>
        <el-button @click="teamDialogVisible = false">取消</el-button>
        <el-button type="primary" @click="saveTeam">保存</el-button>
      </template>
    </el-dialog>

    <el-dialog
      v-model="memberDialogVisible"
      :title="`成员管理 · ${currentTeam?.name || ''}`"
      width="560px"
    >
      <div style="margin-bottom: 12px; display: flex; gap: 8px">
        <el-select v-model="newMemberAgentId" filterable placeholder="选择坐席" style="width: 220px">
          <el-option
            v-for="a in agents"
            :key="a.easemobId"
            :label="a.nickname || a.easemobId"
            :value="a.easemobId"
          />
        </el-select>
        <el-select v-model="newMemberRole" style="width: 140px">
          <el-option v-for="(label, key) in ROLE_LABEL" :key="key" :label="label" :value="key" />
        </el-select>
        <el-button type="primary" @click="addMember">添加</el-button>
      </div>
      <el-table :data="members" border>
        <el-table-column prop="nickname" label="坐席" />
        <el-table-column prop="agentId" label="环信ID" />
        <el-table-column label="角色" width="120">
          <template #default="{ row }">{{ roleLabel(row.role) }}</template>
        </el-table-column>
        <el-table-column label="操作" width="90">
          <template #default="{ row }">
            <el-button link type="danger" @click="removeMember(row)">移除</el-button>
          </template>
        </el-table-column>
      </el-table>
    </el-dialog>
  </div>
</template>
