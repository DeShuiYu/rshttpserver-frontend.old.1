<script setup lang="ts">
import AppNavBar from "@/components/AppNavBar.vue";
import AppBreadCrumb from "@/components/AppBreadCrumb.vue";
import AppDataTable from "@/components/AppDataTable.vue";
import {h, onMounted, ref, watch} from "vue";
import {formatBytes, formatTimestamp} from "@/lib/utils.ts";
// 使用 ColumnDef 格式定义列信息
const filesinfoColumns = [
  {
    accessorKey: 'id',
    header: ''
  },
  {
    accessorKey: 'name',
    header: 'name',
    cell: ({ row }) => {
      return h(
          'div',
          {
            class: 'cursor-pointer  hover:underline hover:text-green-500',
            onClick: () => {
              currentPath.value = currentPath.value + "/" +row.getValue('name')
              // 执行你的逻辑，例如路由跳转
            }
          },
          row.getValue('name')
      )
    }
  },
  {
    accessorKey: 'size',
    header: 'size'
  },
  {
    accessorKey: 'created',
    header: 'created'
  },
  {
    accessorKey: 'modified',
    header: 'modified'
  },
]

// 定义表格数据
const filesinfoData = ref([])
const currentPath = ref('folder1')

watch(currentPath, async (newValue) => {
  console.log('currentPath:', newValue);
  const filesUrl = newValue === '' ? '' : `/${newValue}`
  await fetch(`/api/files/info${filesUrl}`)
      .then(res => res.json())
      .then(data => {
        filesinfoData.value =
          data.data.files.map((d:any,index:number)=>{
            return {
              id: index,
              name: d.name,
              size: formatBytes(d.size,0),
              created: formatTimestamp(d.created),
              modified: formatTimestamp(d.modified),
            }
          })
      })
}, {immediate: true})



</script>

<template>
  <div class="flex flex-col h-screen w-screen items-center">
    <div class="flex flex-col h-screen w-6/10  items-center gap-3">
      <AppNavBar />
      <AppBreadCrumb v-model:cpath="currentPath"/>
      <AppDataTable :columns="filesinfoColumns" :data="filesinfoData" />
    </div>
  </div>
</template>

<style scoped>
</style>
