<!--ランキングテーブルの下部（フッター領域）にあたるUIをまとめる-->
<script setup>
import TabButtons from './TabButtons.vue';
import RankingStatistics from './RankingStatistics.vue';

defineProps({
    tabs:          { type: Array,  required: true },
    selectedTab:   { type: String, required: true },
    filteredCount: { type: Number, required: true },
});

const emit = defineEmits(['update:selectedTab']);
</script>

<template>
    <TabButtons
        :tabs="tabs"
        :selectedTab="selectedTab"
        @update:selectedTab="emit('update:selectedTab', $event)"
    />
    <RankingStatistics :filteredCount="filteredCount" />
</template>
