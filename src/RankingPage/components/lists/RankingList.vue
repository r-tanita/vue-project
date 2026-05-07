<!--RankingItem の集合（リスト）を表す親コンポーネント-->
<script setup>
import { computed } from 'vue';
import RankingItem from '../RankingItem.vue';

const props = defineProps({
    columns:      { type: Array,  required: true },
    filteredGolfC:{ type: Array,  required: true },
    sortKey:      { type: String, default: null   },
    sortOrder:    { type: String, default: null   },
    searchText:   { type: String, default: ''     },
});

const emit = defineEmits(['sort', 'update:searchText']);

const maxTotalPeople = computed(() =>
    Math.max(...props.filteredGolfC.map(c => c.totalPeople || 0), 1)
);
</script>

<template>
    <table class="sort-tag2">
        <thead>
            <tr class="tag-container">
                <th
                    v-for="col in columns"
                    :key="col.key"
                    :class="col.class"
                >
                    <template v-if="col.key === 'search'">
                        <input
                            :value="searchText"
                            @input="emit('update:searchText', $event.target.value)"
                            placeholder="ゴルフ場検索"
                            class="search-input"
                        >
                    </template>
                    <template v-else>
                        <div class="th">
                            {{ col.label }}
                            <template v-if="col.sortable">
                                <div class="sort-buttons">
                                    <button
                                        class="sort-btn"
                                        :class="{ active: sortKey === col.key && sortOrder === 'asc' }"
                                        @click="emit('sort', col.key, 'asc')"
                                    >▲</button>
                                    <button
                                        class="sort-btn"
                                        :class="{ active: sortKey === col.key && sortOrder === 'desc' }"
                                        @click="emit('sort', col.key, 'desc')"
                                    >▼</button>
                                </div>
                            </template>
                        </div>
                    </template>
                </th>
            </tr>
        </thead>
        <tbody v-if="filteredGolfC.length > 0">
            <RankingItem
                v-for="course in filteredGolfC"
                :key="course.name"
                :course="course"
                :maxTotalPeople="maxTotalPeople"
            />
        </tbody>
        <tbody v-else>
            <tr>
                <td colspan="9" style="text-align:center; padding: 12px;">
                    該当するゴルフ場がありません
                </td>
            </tr>
        </tbody>
    </table>
</template>

<style scoped>
.th {
    display: flex;
    justify-content: center;
    align-items: center;
}
.sort-tag2 {
    margin: auto;
    background-color: #c2f5d0;
    border-collapse: collapse;
    font-size: 13px;
    width: 95%;
}

.rank        { width: 29px;  }
.area        { width: 30px;  }
.input-cell  { width: 0px;   }
.col-total-people { width: 390px; }
.col-group-count  { width: 100px; }
.col-b-count      { width: 100px; }

.tag-container th {
    border: 1px solid #ccc;
    font-size: 13px;
    background-color: #c2f5d0;
    height: 50px;
}

.search-input {
    width: 100%;
    padding: 4px 8px;
    border: 1px solid #0ea078;
    border-radius: 4px;
    box-sizing: border-box;
    outline: none;
    font-size: 12px;
}
.search-input:focus {
    border-color: #0c8a66;
    box-shadow: 0 0 3px rgba(14, 160, 120, 0.3);
}
.input-cell {
    min-width: 150px;
    padding: 5px !important;
}

.sort-buttons {
    display: flex;
    flex-direction: column;
}
.sort-btn {
    font-size: 9px;
    padding: 0 4px;
    border: none;
    background: #c2f5d0;
}
.sort-btn.active {
    background-color: #0ea078;
    color: #fff;
    border-color: #0ea078;
}
</style>