<script setup lang="ts">
const colorMode = useColorMode()
const IconSize = 30

const emit = defineEmits<{
  (e: 'navigating', state: boolean): void
}>()

const toggleDarkCircle = async (event: MouseEvent) => {
  // 1. Verificación de soporte (Si el navegador puede usar la transition api)
  emit('navigating', true)
  const x = event.clientX
  const y = event.clientY

  // Qué tamaño tiene que tener el radio del círculo para tapar toda la pantalla
  const endRadius = Math.hypot(
    Math.max(x, window.innerWidth - x),
    Math.max(y, window.innerHeight - y),
  )
  if (!document.startViewTransition) {
    colorMode.preference = colorMode.value === 'dark' ? 'light' : 'dark'
    emit('navigating', false)
    return
  }
  // 2. Iniciamos la transición
  const transition = document.startViewTransition(async () => {
    colorMode.preference = colorMode.value === 'dark' ? 'light' : 'dark'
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
        duration: 500,
        easing: 'cubic-bezier(.76,.32,.29,.99)',
        pseudoElement: '::view-transition-new(root)',
      },
    )
  })

  transition.finished.then(() => {
    emit('navigating', false)
  })
}
</script>

<template>
  <button
    type="button"
    class="group relative flex items-center justify-center w-8 h-8"
    @click="toggleDarkCircle($event)"
  >
    <Icon
      :name="colorMode.value === 'dark' ? 'uil:sun' : 'uil:moon'"
      :size="IconSize"
      class="relative z-10 text-gray-400 transition-transform duration-500 ease-[cubic-bezier(0.34,1.56,0.64,1)]
                 group-hover:text-white group-hover:scale-110 group-active:scale-95"
    />
  </button>
</template>
