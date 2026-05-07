<!--ランキングの統計情報（件数など）を表示するコンポーネント-->
<script setup>
defineProps({
    filteredCount: { type: Number, required: true },
});
</script>

<template>
</template>

<style scoped>
.result-count {
    font-size: 12px;
    color: #555;
    margin-left: 2.5%;
    padding: 4px 0;
}
</style>
