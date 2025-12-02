<script setup lang="ts">
const colorMode = useColorMode()

const toggleDarkMode = () => {
  colorMode.preference = colorMode.value === 'dark' ? 'light' : 'dark'
}
</script>

<template>
  <UApp>
    <div class="flex flex-col h-screen">
      <header class="bg-gradient-to-r from-amber-600 to-orange-500 dark:from-amber-800 dark:to-orange-700 shadow-lg">
        <UContainer class="py-4">
          <div class="flex items-center justify-between">
            <div class="flex items-center gap-3">
              <UIcon name="i-heroicons-building-library" class="w-8 h-8 text-white" />
              <h1 class="text-2xl font-bold text-white tracking-tight">
                Mapista | KHK
              </h1>
            </div>
            <div class="flex items-center gap-2">
              <UBadge color="white" variant="solid" size="lg">
                Czech Castles Map
              </UBadge>
              <UButton
                :icon="colorMode.value === 'dark' ? 'i-heroicons-sun' : 'i-heroicons-moon'"
                color="white"
                variant="ghost"
                @click="toggleDarkMode"
              />
            </div>
          </div>
        </UContainer>
      </header>

      <main class="flex-1 relative overflow-hidden">
        <ClientOnly>
          <CastleMap />
          <template #fallback>
            <div class="flex items-center justify-center h-full bg-gray-100 dark:bg-gray-900">
              <div class="text-center">
                <UIcon name="i-heroicons-map" class="w-16 h-16 text-gray-400 mx-auto mb-4" />
                <p class="text-gray-500">Loading map...</p>
              </div>
            </div>
          </template>
        </ClientOnly>
      </main>

      <footer class="bg-gray-100 dark:bg-gray-800 border-t border-gray-200 dark:border-gray-700">
        <UContainer class="py-3">
          <p class="text-center text-sm text-gray-500 dark:text-gray-400">
            Vibecoded with &lt;3. Opendata from <a href="https://datakhk.cz" target="_blank" class="text-amber-600 dark:text-amber-400 hover:underline">datakhk.cz</a>
          </p>
        </UContainer>
      </footer>
    </div>
  </UApp>
</template>
