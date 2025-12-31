<script setup lang="ts">
import { nextTick } from 'vue' // Importante para asegurar el ciclo de actualización
import type { RouteLocationRaw } from 'vue-router'

const props = defineProps<{
  path: RouteLocationRaw
}>()

/**
 * Esto es un reemplazo a $router, en teoría son lo mismo pero useRouter() devuelve el tipo y la firma
 */
const router = useRouter()

/**
 * Esta función se encarga de animar ViewTransitionApi y también se encarga de usar el router
 * para navegar a la siguiente ruta.
 */
const navigateWithCircleEffect = async (event: MouseEvent) => {
  const to = props.path

  const currentPath = useRoute().path
  // Un pasito opcional para no realizar acciones innecesarias
  if (currentPath === to) return
  // 1. Verificación de soporte (Si el navegador puede usar la transition api)
  if (!document.startViewTransition) {
    router.push(to)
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
}
</script>

<template>
  <NuxtLink
    :to="path"
    @click.prevent="navigateWithCircleEffect($event)"
  >
    <template #default>
      <slot />
    </template>
  </NuxtLink>
</template>
