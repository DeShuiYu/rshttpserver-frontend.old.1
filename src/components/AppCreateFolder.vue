<script setup lang="ts">
import { Button } from '@/components/ui/button'
import {
  Dialog,
  DialogContent,
  DialogDescription,
  DialogFooter,
  DialogHeader,
  DialogTitle,
  DialogTrigger,
} from '@/components/ui/dialog'
import {ArrowUpIcon, FolderPlus, House} from 'lucide-vue-next';
import { Input } from '@/components/ui/input'
import { Label } from '@/components/ui/label'
import {ref} from "vue";




// 1. 定义控制弹窗显示的状态
const isOpen = ref(false)
const foldername = ref('')
const isLoading = ref(false)

// 2. 定义点击 Save 时的处理函数
const handleSave = async () => {
  if (!foldername.value) return // 简单的验证

  try {
    isLoading.value = true

    // 模拟异步 API 请求 (例如等待 1 秒)
    console.log('create folder...')
    await new Promise((resolve) => setTimeout(resolve, 1000))

    isOpen.value = false
  } catch (error) {
    console.error( error)
  } finally {
    isLoading.value = false
  }
}

</script>

<template>
  <Dialog v-model:open="isOpen">
    <DialogTrigger as-child>
      <Button variant="outline">
        <FolderPlus class="mr-2 h-4 w-4"/> new folder
      </Button>
    </DialogTrigger>

    <DialogContent class="sm:max-w-[425px]">
      <DialogHeader>
        <DialogTitle>Create Folder</DialogTitle>
        <DialogDescription>
            input folder name
        </DialogDescription>
      </DialogHeader>

      <div class="grid gap-3 py-4">
        <div class="grid grid-cols-3 items-center gap-1">
          <Label for="idfoldername" class="text-right col-span-1  justify-center">
            Folder Name
          </Label>
          <Input
              id="idfoldername"
              v-model="foldername"
              class="col-span-2"
          />
        </div>
      </div>

      <DialogFooter>
        <Button variant="outline" @click="isOpen = false">
          Cancel
        </Button>

        <Button type="submit" @click="handleSave" :disabled="isLoading">
          {{ isLoading ? 'saving...' : 'save' }}
        </Button>
      </DialogFooter>
    </DialogContent>
  </Dialog>
</template>
