<script setup lang="ts">
import type { GeoJSON, Feature } from 'geojson'

const GEOJSON_URL = 'https://services6.arcgis.com/ogJAiK65nXL1mXAW/arcgis/rest/services/Hrady/FeatureServer/0/query?outFields=*&where=1%3D1&f=geojson'

const mapContainer = ref<HTMLElement | null>(null)
let map: any = null
let geoJsonLayer: any = null
let leaflet: any = null
let castleIcon: any = null

const geojsonData = ref<GeoJSON | null>(null)
const castleCount = ref(0)
const loading = ref(true)
const error = ref<string | null>(null)
const selectedDistrict = ref<string | null>(null)

const districts = computed(() => {
  if (!geojsonData.value || !('features' in geojsonData.value)) return []

  const uniqueDistricts = new Set<string>()
  for (const feature of geojsonData.value.features) {
    const district = feature.properties?.nazev_okresu
    if (district) uniqueDistricts.add(district)
  }
  return Array.from(uniqueDistricts).sort().map(d => ({ label: d, value: d }))
})

const districtOptions = computed(() => [
  { label: 'All districts', value: null },
  ...districts.value
])

const filteredFeatures = computed(() => {
  if (!geojsonData.value || !('features' in geojsonData.value)) return []

  if (!selectedDistrict.value) {
    return geojsonData.value.features
  }

  return geojsonData.value.features.filter(
    (f: Feature) => f.properties?.nazev_okresu === selectedDistrict.value
  )
})

function updateMapMarkers() {
  if (!map || !leaflet) return

  if (geoJsonLayer) {
    map.removeLayer(geoJsonLayer)
  }

  const filteredGeoJson: GeoJSON = {
    type: 'FeatureCollection',
    features: filteredFeatures.value
  }

  geoJsonLayer = leaflet.geoJSON(filteredGeoJson, {
    pointToLayer: (_feature: Feature, latlng: any) => {
      return leaflet.marker(latlng, { icon: castleIcon })
    },
    onEachFeature: (feature: Feature, layer: any) => {
      const props = feature.properties || {}
      const name = props.nazev || 'Unknown Castle'
      const district = props.nazev_okresu || ''
      const municipality = props.nazev_obce || ''
      const www = props.www || ''

      const popupContent = `
        <div class="castle-popup">
          <h3 class="font-semibold text-base text-gray-900 mb-1">${name}</h3>
          ${district ? `<p class="text-sm text-gray-500">${district}${municipality ? ` - ${municipality}` : ''}</p>` : ''}
          ${www ? `<a href="${www}" target="_blank" class="text-sm text-amber-600 hover:text-amber-700 font-medium mt-2 inline-block">Visit website &rarr;</a>` : ''}
        </div>
      `
      layer.bindPopup(popupContent, { className: 'castle-popup-wrapper' })
    }
  }).addTo(map)

  castleCount.value = filteredFeatures.value.length

  if (filteredFeatures.value.length > 0 && geoJsonLayer.getBounds().isValid()) {
    map.fitBounds(geoJsonLayer.getBounds(), { padding: [50, 50] })
  }
}

watch(selectedDistrict, () => {
  updateMapMarkers()
})

onMounted(async () => {
  if (!mapContainer.value) return

  leaflet = await import('leaflet')

  castleIcon = leaflet.icon({
    iconUrl: 'https://raw.githubusercontent.com/pointhi/leaflet-color-markers/master/img/marker-icon-red.png',
    shadowUrl: 'https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.9.4/images/marker-shadow.png',
    iconSize: [25, 41],
    iconAnchor: [12, 41],
    popupAnchor: [1, -34],
    shadowSize: [41, 41]
  })

  map = leaflet.map(mapContainer.value).setView([50.2, 15.8], 9)

  leaflet.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
    attribution: '&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors'
  }).addTo(map)

  try {
    const response = await fetch(GEOJSON_URL)
    if (!response.ok) throw new Error('Failed to fetch castle data')

    geojsonData.value = await response.json()
    updateMapMarkers()
  } catch (e) {
    error.value = e instanceof Error ? e.message : 'Unknown error'
  } finally {
    loading.value = false
  }
})

onUnmounted(() => {
  if (map) {
    map.remove()
  }
})
</script>

<template>
  <div class="relative w-full h-full">
    <!-- Loading overlay -->
    <div
      v-if="loading"
      class="absolute inset-0 z-[1000] flex items-center justify-center bg-white/80 dark:bg-gray-900/80 backdrop-blur-sm"
    >
      <UCard class="text-center">
        <div class="flex flex-col items-center gap-3 p-4">
          <UIcon name="i-heroicons-arrow-path" class="w-8 h-8 text-amber-500 animate-spin" />
          <p class="text-gray-600 dark:text-gray-300">Loading castles...</p>
        </div>
      </UCard>
    </div>

    <!-- Error message -->
    <div
      v-if="error"
      class="absolute top-4 left-1/2 -translate-x-1/2 z-[1000]"
    >
      <UAlert
        color="red"
        variant="solid"
        :title="error"
        icon="i-heroicons-exclamation-triangle"
      />
    </div>

    <!-- Filter and count panel -->
    <div
      v-if="!loading && !error"
      class="absolute top-4 left-4 right-4 z-[1000] flex flex-wrap items-center gap-3"
    >
      <!-- District filter -->
      <UCard class="shadow-lg">
        <div class="flex items-center gap-3">
          <UIcon name="i-heroicons-funnel" class="w-5 h-5 text-gray-400" />
          <USelect
            v-model="selectedDistrict"
            :items="districtOptions"
            placeholder="Filter by district"
            class="w-48"
          />
        </div>
      </UCard>

      <!-- Castle count -->
      <UCard class="shadow-lg ml-auto">
        <div class="flex items-center gap-2">
          <UIcon name="i-heroicons-building-library" class="w-5 h-5 text-amber-500" />
          <span class="font-semibold text-gray-700 dark:text-gray-200">{{ castleCount }}</span>
          <span class="text-gray-500 dark:text-gray-400">castles</span>
        </div>
      </UCard>
    </div>

    <!-- Map container -->
    <div ref="mapContainer" class="w-full h-full"></div>
  </div>
</template>

<style>
@reference "~/assets/css/main.css";

.castle-popup-wrapper .leaflet-popup-content-wrapper {
  @apply rounded-xl shadow-xl border-0 p-0 overflow-hidden;
}

.castle-popup-wrapper .leaflet-popup-content {
  @apply m-0 p-3;
}

.castle-popup-wrapper .leaflet-popup-tip {
  @apply bg-white;
}
</style>
