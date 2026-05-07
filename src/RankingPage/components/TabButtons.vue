<script setup>
defineProps({
    tabs:        { type: Array,  required: true },
    selectedTab: { type: String, required: true },
});

const emit = defineEmits(['update:selectedTab']);
</script>

<template>
    <div class="button-wrapper">
        <div class="button-container">
            <button
                v-for="tab in tabs"
                :key="tab.id"
                :class="[tab.class, { active: selectedTab === tab.id }]"
                @click="emit('update:selectedTab', tab.id)"
            >
                {{ tab.label }}
            </button>
        </div>
    </div>
</template>

<style scoped>
.button-wrapper {
    justify-content: center;
    display: flex;
}
.button-container {
    background-color: #0ea078;
    width: 95%;
    display: flex;
    justify-content: flex-end;
    box-sizing: border-box;
    padding: 2px;
}
.button-container button {
    font-size: 10px;
    padding: 3px;
    width: 90px;
    border: 1px solid #0ea078;
    cursor: pointer;
}
.button-container button.active {
    background-color: #f7eba2;
}
</style>
