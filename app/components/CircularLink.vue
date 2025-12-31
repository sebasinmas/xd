<script setup lang="ts">
import { nextTick } from 'vue' // Importante para asegurar el ciclo de actualización
import type { RouteLocationRaw } from 'vue-router'

const props = defineProps<{
  path: RouteLocationRaw
}>()

const emit = defineEmits<{
  (e: 'navigating', state: boolean): void
}>()

const isNavigatingLocal = ref(false)

/**
 * Esto es un reemplazo a $router, en teoría son lo mismo pero useRouter() devuelve el tipo y la firma
 */
const router = useRouter()
const route = useRoute()
/**
 * Esta función se encarga de animar ViewTransitionApi y también se encarga de usar el router
 * para navegar a la siguiente ruta.
 */
const navigateWithCircleEffect = async (event: MouseEvent) => {
  const to = props.path

  const currentPath = route.path
  // Un pasito opcional para no realizar acciones innecesarias
  if (currentPath === to) return

  // En el caso de que se sobrevivó al filtro pasamos a true el estado de navegación
  emit('navigating', true)
  isNavigatingLocal.value = true
  // 1. Verificación de soporte (Si el navegador puede usar la transition api)
  if (!document.startViewTransition) {
    router.push(to)
    emit('navigating', false)
    isNavigatingLocal.value = false
    return
  }

  const x = event.clientX
  const y = event.clientY

  // Qué tamaño tiene que tener el radio del círculo para tapar toda la pantalla
  const endRadius = Math.hypot(
    Math.max(x, window.innerWidth - x),
    Math.max(y, window.innerHeight - y),
  )

  // 2. Iniciamos la transición
  const transition = document.startViewTransition(async () => {
    // Primero navegamos
    await router.push(to)
    // ESPERAMOS a que Vue actualice el DOM de la nueva página
    await nextTick()
  })

  // 3. Ejecutamos la animación
  transition.ready.then(() => {
    document.documentElement.animate(
      {
        clipPath: [
          `circle(0px at ${x}px ${y}px)`,
          `circle(${endRadius}px at ${x}px ${y}px)`,
        ],
      },
      {
        duration: 600,
        easing: 'cubic-bezier(.76,.32,.29,.99)',
        pseudoElement: '::view-transition-new(root)',
      },
    )
  })

  transition.finished.then(() => {
    emit('navigating', false)
    isNavigatingLocal.value = false
  })
}
</script>

<template>
  <NuxtLink
    v-slot="{ isActive, isExactActive }"
    :to="path"
    @click.prevent="navigateWithCircleEffect($event)"
  >
    <slot
      v-bind="{
        isActive,
        isExactActive,
        isNavigatingLocal,
      }"
    />
  </NuxtLink>
</template>
