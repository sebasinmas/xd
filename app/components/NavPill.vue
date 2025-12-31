<script setup lang="ts">
import type { RouteLocationRaw } from 'vue-router'
import ToggleColorMode from './ToggleColorMode.vue'

interface RutaMetaData {
  icon: string
  path: RouteLocationRaw
}

const isNavigating = ref(false)

const IconSize = 30

const routesObject: Record<string, RutaMetaData> = {
  home: {
    icon: 'uil:house-user',
    path: '/',
  },
  saldo: {
    icon: 'uil:chart',
    path: '/saldo',
  },
  cuenta: {
    icon: 'uil:user',
    path: '/cuenta',
  },
}
</script>

<template>
  <Transition
    name="float-up"
    appear
  >
    <nav
      :class="[
        'flex fixed bottom-10 align-middle justify-center left-1/2 -translate-x-1/2 bg-white/20 backdrop-blur-xs z-150',
        'shadow-black/10 border border-white/30 rounded-full px-6 py-3 gap-8 transition-all nav-pill-transition',
        isNavigating ? 'scale-105' : 'hover:scale-105',
      ]"
    >
      <template
        v-for="(value, key, index) in routesObject"
        :key="index"
      >
        <CircularLink
          v-slot="{ isActive, isNavigatingLocal }"
          class="group relative flex items-center justify-center w-12 h-12"
          :path="value.path"
          @navigating="(val) => isNavigating = val"
        >
          <span
            v-if="isActive"
            class="absolute inset-0 m-auto w-8 h-8 rounded-full bg-green-500/20 blur-md transition-all duration-500"
          />
          <Icon
            :name="value.icon"
            :size="IconSize"
            :class="[
              'relative z-10 transition-transform duration-500 ease-[cubic-bezier(0.34,1.56,0.64,1)]',
              isActive
                ? 'text-green-400 scale-110 drop-shadow-[0_0_8px_rgba(74,222,128,0.5)]'
                : (isNavigatingLocal) // <--- AQUÍ ESTÁ EL TRUCO
                  ? 'text-white -translate-y-1 scale-110' // Estado FORZADO (Congelado)
                  : 'text-gray-400 group-hover:text-white group-hover:-translate-y-1 group-hover:scale-110', // Estado Normal (Hover CSS)
            ]"
          />
        </CircularLink>
      </template>
      <!-- class="group relative flex items-center justify-center w-12 h-12" -->
      <ToggleColorMode class="group relative flex items-center justify-center w-12 h-12" />
    </nav>
  </Transition>
</template>

<style lang="css">
.navpill-transition {
  view-transition-name: navpill;
}
.float-up-enter-active {
  transition: all .8s cubic-bezier(0.17, 0.55, 0.55, 1);
}
.float-up-enter-from {
  /* opacity: 0; */
  transform: translateY(40px);
}
</style>
