<script setup>
import { ScrollAreaRoot, ScrollAreaScrollbar, ScrollAreaThumb, ScrollAreaViewport } from 'reka-ui'
</script>

<template>
  <p>Swipe horizontally on a trackpad over the cards: they scroll. Swipe the same way with the pointer over the gray scrollbar: they do not.</p>
  <ScrollAreaRoot type="always" style="position: relative; width: 400px; height: 120px; overflow: hidden; border: 1px solid #ccc">
    <ScrollAreaViewport style="width: 100%; height: 100%">
      <div style="display: flex; gap: 8px; width: max-content">
        <div v-for="i in 30" :key="i" style="width: 100px; height: 80px; background: #ddd">{{ i }}</div>
      </div>
    </ScrollAreaViewport>
    <ScrollAreaScrollbar orientation="horizontal" style="display: flex; flex-direction: column; height: 12px; background: #eee">
      <ScrollAreaThumb style="flex: 1; background: gray; border-radius: 6px" />
    </ScrollAreaScrollbar>
  </ScrollAreaRoot>
</template>
