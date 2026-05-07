<script setup>
import { ref, computed, onMounted } from 'vue';
import RankingList from './components/lists/RankingList.vue';
import RankingFooter from './components/RankingFooter.vue';

function toHiragana(str) {
  return str.replace(/[ァ-ヶ]/g, ch =>
    String.fromCharCode(ch.charCodeAt(0) - 0x60)
  );
}

const text       = ref('');
const sortKey    = ref(null);
const sortOrder  = ref(null);
const selectedTab = ref('top');

const tabs = [
    { id: 'top',       label: 'TOP',         class: 'top'        },
    { id: 'MV',        label: 'MV比',        class: 'mv'         },
    { id: 'gender',    label: '性別',        class: 'gender'     },
    { id: 'age',       label: '年齢',        class: 'age'        },
    { id: 'startTime', label: 'スタート時間', class: 'start-time' },
    { id: 'table',     label: '表',          class: 'table'      },
];

const columns = [
    { key: 'rank',        label: '順位',    class: 'rank',             sortable: false },
    { key: 'area',        label: '全国',    class: 'area',             sortable: false },
    { key: 'search',      label: '検索',    class: 'input-cell',       sortable: false },
    { key: 'totalPeople', label: '総人数',  class: 'col-total-people', sortable: true  },
    { key: 'hCount',      label: 'H数',     class: 'col-h-count',      sortable: true  },
    { key: 'groupCount',  label: '組数',    class: 'col-group-count',  sortable: true  },
    { key: 'bCount',      label: 'B数',     class: 'col-b-count',      sortable: true  },
    { key: '18h',         label: '18H換算', class: 'th-18h',           sortable: false },
    { key: 'sns',         label: 'SNS',     class: 'sns',              sortable: false },
];

const golfC = ref([
    { rank: 1, area: '東京', name: '東京ゴルフクラブ', hCount: 18, totalPeople: 4000, groupCount: 30, bCount: 4, '18h': 0,  sns: 'X'         },
    { rank: 2, area: '埼玉', name: '埼玉ゴルフクラブ', hCount: 27, totalPeople: 4050,  groupCount: 10, bCount: 2, '18h': 0,  sns: 'Instagram' },
    { rank: 3, area: '千葉', name: '千葉ゴルフクラブ', hCount: 36, totalPeople: 100,  groupCount: 35, bCount: 3, '18h': 20, sns: 'Facebook'  },
]);

const golfCEnriched = ref(golfC.value);

onMounted(async () => {
    const kuroshiro = new Kuroshiro();
    await kuroshiro.init(new KuromojiAnalyzer({ dictPath: '/dict/' }));
    golfCEnriched.value = await Promise.all(
        golfC.value.map(async course => ({
            ...course,
            nameKana: await kuroshiro.convert(course.name, { to: 'hiragana' }),
            areaKana: await kuroshiro.convert(course.area, { to: 'hiragana' }),
        }))
    );
});

const filteredGolfC = computed(() => {
    let list = text.value
        ? golfCEnriched.value.filter(course => {
            const searchWord = toHiragana(text.value.toLowerCase());
            return (
                course.name.toLowerCase().includes(searchWord) ||
                course.area.toLowerCase().includes(searchWord) ||
                (course.nameKana ?? '').includes(searchWord) ||
                (course.areaKana ?? '').includes(searchWord)
            );
          })
        : golfCEnriched.value;

    if (sortKey.value && sortOrder.value) {
        list = [...list].sort((a, b) => {
            const va = a[sortKey.value] ?? 0;
            const vb = b[sortKey.value] ?? 0;
            return sortOrder.value === 'asc' ? va - vb : vb - va;
        });
    }

    return list;
});

function handleSort(key, order) {
    if (sortKey.value === key && sortOrder.value === order) {
        sortKey.value   = null;
        sortOrder.value = null;
    } else {
        sortKey.value   = key;
        sortOrder.value = order;
    }
}
</script>

<template>
    <div class="page-name">ランキング</div>
    <div class="table-container">
        <RankingFooter
            :tabs="tabs"
            :selectedTab="selectedTab"
            :filteredCount="filteredGolfC.length"
            @update:selectedTab="selectedTab = $event"
        />
        <RankingList
            :columns="columns"
            :filteredGolfC="filteredGolfC"
            :sortKey="sortKey"
            :sortOrder="sortOrder"
            v-model:searchText="text"
            @sort="handleSort"
        />  
    </div>
</template>

<style scoped>
.page-name {
    padding: 10px;
    font-size: 25px;
    margin-left: 18px;
}
</style>
