<template>
  <div class="log-box">
    <div class="log-table">
      <el-table v-loading="loading" :data="dataSource" :row-key="getRowKey" height="100%">
        <el-table-column prop="operate" label="操作" />
        <el-table-column prop="passport" label="用户" />
        <el-table-column prop="time" label="时间" />
      </el-table>
    </div>
    <el-pagination v-model:current-page="pageIndex" v-model:page-size="pageSize" class="log-pagination" :total="total"
      :page-sizes="[10, 20, 50]" layout="total, sizes, prev, pager, next, jumper" @size-change="handleSizeChange"
      @current-change="handleCurrentChange" />
  </div>
</template>

<script lang="ts" setup>
import { onMounted, ref } from 'vue'

import { getLogListAPI } from '@/api/log'

const loading = ref(false)
const pageIndex = ref(1)
const pageSize = ref(50)
const total = ref(0)

const fetchData = async (page: number, size: number) => {
  loading.value = true

  const { data, total: totalCount } = await getLogListAPI({ page, pageSize: size })

  dataSource.value = data.map((item) => {
    item.operate = '登录'
    return item
  })
  total.value = totalCount

  loading.value = false
}

const handleSizeChange = (size: number) => {
  // 如果修改了 pageSize, 应该把 pageIndex 重置为 1
  pageIndex.value = 1
  fetchData(1, size)
}

const handleCurrentChange = (page: number) => {
  fetchData(page, pageSize.value)
}

onMounted(() => fetchData(pageIndex.value, pageSize.value))

interface Log {
  id: number
  passport: string
  time: string
}

const dataSource = ref<Log[]>([])

const getRowKey = (record: Log) => record.id
</script>
<style lang="less" scoped>
.log-box {
  height: 100%;
  display: flex;
  flex-direction: column;
}

.log-table {
  flex: 1;
  min-height: 0;
}

.log-pagination {
  margin-top: 12px;
  justify-content: flex-end;
}
</style>
