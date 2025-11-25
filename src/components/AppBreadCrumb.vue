<script setup lang="ts">
import {
  Breadcrumb,
  BreadcrumbEllipsis,
  BreadcrumbItem,
  BreadcrumbLink,
  BreadcrumbList,
  BreadcrumbPage,
  BreadcrumbSeparator,
} from '@/components/ui/breadcrumb';
import {
  DropdownMenu,
  DropdownMenuContent,
  DropdownMenuItem,
  DropdownMenuTrigger,
} from '@/components/ui/dropdown-menu';
import {Button} from '@/components/ui/button';
import {ArrowUpIcon, FolderPlus, House} from 'lucide-vue-next';
import {ref, watch} from "vue";
import AppCreateFolder from "@/components/AppCreateFolder.vue";
import AppFileUpload from "@/components/AppFileUpload.vue";
const props = defineProps<{
  cpath: string
}>()
const cpaths = ref<string[]>([])
watch(() => props.cpath, async (newValue) => {
  cpaths.value = newValue ? newValue.split('/') : []
}, {immediate: true})
</script>

<template>
  <div class="flex flex-row items-center justify-between w-full h-10 shadow-md rounded-md ">
    <div class="flex-1 flex pl-3">
      <Breadcrumb>
        <BreadcrumbList>
          <BreadcrumbItem>
            <BreadcrumbLink @click="$emit('update:cpath','')">
              <span class="flex flex-row items-center gap-1"><House/>Home</span>
            </BreadcrumbLink>
          </BreadcrumbItem>
          <BreadcrumbSeparator v-if="cpaths.length>0"/>
          <BreadcrumbItem v-if="cpaths.length > 3">
            <DropdownMenu>
              <DropdownMenuTrigger class="flex items-center gap-1">
                <BreadcrumbEllipsis class="h-4 w-4"/>
                <span class="sr-only">Toggle menu</span>
              </DropdownMenuTrigger>
              <DropdownMenuContent align="start">
                <DropdownMenuItem
                    v-for="(item,i) in cpaths.slice(0, cpaths.length - 3)"
                    :key="i"
                    @click="$emit('update:cpath', cpaths.slice(0, i + 1).join('/'))"
                >
                  {{ item }}
                </DropdownMenuItem>
              </DropdownMenuContent>
            </DropdownMenu>
          </BreadcrumbItem>
          <BreadcrumbSeparator v-if="cpaths.length > 3"/>
          <BreadcrumbItem>
            <BreadcrumbLink v-if="cpaths.length>1"
                            @click="$emit('update:cpath', cpaths.slice(0, cpaths.length - 1).join('/'))"
            >
              {{ cpaths[cpaths.length - 2] }}
            </BreadcrumbLink>
          </BreadcrumbItem>
          <BreadcrumbSeparator v-if="cpaths.length > 1"/>
          <BreadcrumbItem>
            <BreadcrumbPage v-if="cpaths.length>0">{{ cpaths[cpaths.length - 1] }}</BreadcrumbPage>
          </BreadcrumbItem>
        </BreadcrumbList>
      </Breadcrumb>
    </div>
    <div class="flex-1 flex flex-row justify-end items-center h-full gap-3 pr-3">
      <AppCreateFolder />
      <AppFileUpload />
<!--      <Button variant="secondary">-->
<!--        <ArrowUpIcon/>-->
<!--        Upload-->
<!--      </Button>-->
    </div>
  </div>
</template>
