<script setup>
import { computed, onBeforeUnmount, onMounted, ref, shallowRef, watch } from 'vue'
import { useData } from 'vitepress'

const props = defineProps({
  code: { type: String, required: true },
})

const { isDark } = useData()
const markdown = computed(() => decodeURIComponent(props.code))
const settings = shallowRef(null)
const failed = ref(false)
const panel = ref(null)
const diagram = ref(null)
const nativeFullscreen = ref(false)
const viewportFullscreen = ref(false)
const isFullscreen = computed(() => nativeFullscreen.value || viewportFullscreen.value)

function syncFullscreen() {
  nativeFullscreen.value = document.fullscreenElement === panel.value
}

async function toggleFullscreen() {
  if (viewportFullscreen.value) {
    viewportFullscreen.value = false
    return
  }
  if (nativeFullscreen.value) {
    await document.exitFullscreen()
    return
  }

  if (document.fullscreenEnabled && panel.value?.requestFullscreen) {
    try {
      await panel.value.requestFullscreen()
      return
    } catch {
      // An embedded browser can deny native fullscreen.
    }
  }
  viewportFullscreen.value = Boolean(panel.value)
}

function closeOnEscape(event) {
  if (event.key === 'Escape' && viewportFullscreen.value) {
    viewportFullscreen.value = false
  }
}

watch(isFullscreen, () => diagram.value?.mm?.fit(), { flush: 'post' })

onMounted(async () => {
  document.addEventListener('keydown', closeOnEscape)
  try {
    const [{ remarkMath, mathContent }, { defaultContentPlugins }] = await Promise.all([
      import('@markmap/plugin-math'),
      import('@markmap/render'),
      import('@markmap/element'),
    ])
    settings.value = {
      parseOptions: { plugins: [remarkMath] },
      options: { plugins: [...defaultContentPlugins, mathContent] },
    }
  } catch (error) {
    console.error('Markmap failed to load:', error)
    failed.value = true
  }
})

onBeforeUnmount(() => document.removeEventListener('keydown', closeOnEscape))
</script>

<template>
  <div v-if="settings" class="markmap-frame">
    <div
      ref="panel"
      class="markmap-panel"
      :class="{ 'markmap-viewport': viewportFullscreen }"
      @fullscreenchange="syncFullscreen"
    >
      <component
        :is="'markmap-view'"
        ref="diagram"
        class="markmap-diagram"
        :markdown.prop="markdown"
        :parseOptions.prop="settings.parseOptions"
        :options.prop="settings.options"
        :color-scheme="isDark ? 'dark' : 'light'"
        toolbar
      />
      <button class="markmap-fullscreen-button" type="button" @click="toggleFullscreen">
        {{ isFullscreen ? '退出全屏' : '全屏' }}
      </button>
    </div>
  </div>
  <div v-else>
    <p v-if="failed" role="status">思维导图加载失败，以下是原始 Markdown。</p>
    <pre>{{ markdown }}</pre>
  </div>
</template>

<style scoped>
.markmap-frame {
  height: 400px;
  margin: 16px 0;
}

.markmap-panel {
  position: relative;
  height: 100%;
  overflow: hidden;
  border: 1px solid var(--vp-c-divider);
  border-radius: 8px;
  background: var(--vp-c-bg);
}

.markmap-panel:fullscreen,
.markmap-viewport {
  width: 100%;
  height: 100%;
  border: 0;
  border-radius: 0;
}

.markmap-viewport {
  position: fixed;
  z-index: 1000;
  inset: 0;
}

.markmap-diagram {
  display: block;
  width: 100%;
  height: 100%;
}

.markmap-fullscreen-button {
  position: absolute;
  top: 8px;
  right: 8px;
  min-height: 36px;
  padding: 4px 12px;
  border: 1px solid var(--vp-c-divider);
  border-radius: 6px;
  background: var(--vp-c-bg);
  color: var(--vp-c-text-1);
  font-size: 14px;
}

.markmap-fullscreen-button:hover {
  background: var(--vp-c-bg-soft);
}

.markmap-fullscreen-button:focus-visible {
  outline: 2px solid var(--vp-c-brand-1);
  outline-offset: 2px;
}
</style>
