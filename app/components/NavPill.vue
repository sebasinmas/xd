<script setup lang="ts">
import type { RouteLocationRaw } from 'vue-router'

const route = useRoute()
const router = useRouter()

interface RutaMetaData {
  icon: string
  path: RouteLocationRaw
}

const IconSize = 30

const routesObject: Record<string, RutaMetaData> = {
  home: {
    icon: 'uim:house-user',
    path: '/',
  },
  saldo: {
    icon: 'uim:chart',
    path: '/saldo',
  },
  cuenta: {
    icon: 'uim:user-nurse',
    path: '/cuenta',
  },
}
</script>

<template>
  <navbar class="fixed bg-gray-100 flex gap-x-5 bottom-10 left-1/2 -translate-x-1/2 w-fit max-w-lg rounded-full shadow-lg items-center align-middle py-2 px-4">
    <template
      v-for="value, key, index in routesObject"
      :key="index"
    >
      <CircularLink :path="value.path">
        <Icon
          :name="value.icon"
          :size="IconSize"
          style="color: green;"
        />
      </CircularLink>
    </template>
  </navbar>
</template>
