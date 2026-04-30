<script setup>
import { ref, computed } from 'vue';
const text = ref('');

//ボタンを配列にする
const tabs = [
    { id: 'top', label: 'TOP', class: 'top' },
    { id: 'MV', label: 'MV比', class: 'mv' },
    { id: 'gender', label: '性別', class: 'gender' },
    { id: 'age', label: '年齢', class: 'age' },
    { id: 'startTime', label: 'スタート時間', class: 'start-time' },
    { id: 'table', label: '表', class: 'table' },
];
//現在選ばれているボタンIDを保持 初期値はtop
const selectedTab = ref('top');

// カラム定義の配列を追加
const columns = [
    { key: 'rank',        label: '順位',    class: 'rank',             sortable: false },
    { key: 'area',        label: '全国',    class: 'area',             sortable: false },
    { key: 'search',      label: '検索',    class: 'input-cell',       sortable: false },
    { key: 'hCount',      label: 'H数',     class: 'col-h-count',      sortable: true  },
    { key: 'totalPeople', label: '総人数',  class: 'col-total-people', sortable: true  },
    { key: 'groupCount',  label: '組数',    class: 'col-group-count',  sortable: true  },
    { key: 'bCount',      label: 'B数',     class: 'col-b-count',      sortable: false },
    { key: '18h',         label: '18H換算', class: 'th-18h',           sortable: false },
    { key: 'sns',         label: 'SNS',     class: 'sns',              sortable: false },
];



//モックデータ作成
const golfC = ref([
    {
        rank: 1,
        area: '東京',
        name: '東京ゴルフクラブ',
        hCount: 18,
        totalPeople: 150,
        groupCount: 30,
        '18h': 0,
        sns: 'X'
    },
    {
        rank: 2,
        area: '埼玉',
        name: '埼玉ゴルフクラブ',
        hCount: 30,
        totalPeople: 50,
        groupCount: 10,
        '18h': 0,
        sns: 'Instagram'
    },
    {
        rank: 3,
        area: '千葉',
        name: '千葉ゴルフクラブ',
        hCount: 90,
        totalPeople: 20,
        groupCount: 35,
        '18h': 20,
        sns: 'Facebook'
    }
]);

//-----フィルタリング機能-----
// 「計算された値」を定義。中身のデータ(textやgolfC)が変わると自動で再計算される。
const filteredGolfC = computed(() => {

    // 1. 【ガード句】もし検索窓(text)が空っぽだったら...
    if(!text.value) {
        return golfC.value; // そのまま全部のリストを返す（何も隠さない）
    }

    // 2. 【フィルター処理】リストの中から条件に合うものだけを絞り込む
    return golfC.value.filter(course => {
        
        // 3. 【正規化】検索ワードを小文字に変換（大文字・小文字の差を無視するため）
        const searchWord = text.value.toLowerCase();
        
        // 4. 【判定】ゴルフ場名、またはエリアに検索ワードが含まれているか？
        return (
            // 名前を小文字にして、検索ワードが含まれるかチェック
            course.name.toLowerCase().includes(searchWord) || 
            // または、地域名を小文字にして、検索ワードが含まれるかチェック
            course.area.toLowerCase().includes(searchWord) 
        );
    });
});

</script>

<template>
    <!--順位、全国、などのタグ-->
    <div class="page-name">ランキング</div>

    <div class="table-container">
        <div class="button-wrapper">
            <div class="button-container">
                <button
                v-for="tab in tabs"
                :key="tab.id"
                :class="[tab.class, { active: selectedTab === tab.id }]"
                @click="selectedTab = tab.id"
                >
                {{ tab.label }}
                </button>
                <!-- 
                v-for="tab in tabs" ・・・配列の中身を一つずつ取り出してボタンを作成
                :key="tab.id" ・・・Vueに対して「このボタンは、順番がどこにあろうと 'top' というIDを持つ個体」と伝えている
                :class="[tab.class, { active: selectedTab === tab.id }]" ・・・クリックされたときselectedTabの値をtab.idに書き換える
                @click="selectedTab = tab.id"・・・条件付きクラスと呼ばれる仕組み
                「現在選択されているID（selectedTab）」と「そのボタンのID（tab.id）」が一致する場合だけ
                HTMLに active というクラスを付与
                -->
            </div>
        </div>
        <table class="sort-tag2">
            <thead>
                <tr class="tag-container">
                    <th
                        v-for="col in columns"
                        :key="col.key"
                        :class="col.class"
                    >
                        <template v-if="col.key === 'search'">
                            <input v-model="text" 
                            placeholder="ゴルフ場検索"
                            class="search-input"
                            >
                        </template>
                        <template v-else>
                            {{ col.label }}
                        </template>
                    </th>
                </tr>
            </thead>
            <tbody>
                <tr v-for="course in filteredGolfC" :key="course.name">
                    <td class="rank">{{ course.rank }}</td>
                    <td class="area">{{ course.area }}</td>
                    <td class="input-cell">{{ course.name }}</td>
                    <td class="col-h-count">{{ course.hCount }}</td>
                    <td class="col-total-people">{{ course.totalPeople }}</td>
                    <td class="col-group-count">{{ course.groupCount }}</td>
                    <td class="col-b-count">{{ course.bCount || 0 }}</td>
                    <td class="th-18h">{{ course.convert18h || 0 }}</td>
                    <td class="sns">{{ course.sns }}</td>
                </tr>
            </tbody>
        </table>
    </div>
</template>

<style scoped>
.page-name {
    padding: 10px;
    font-size: 25px;
    margin-left: 18px;
}
.sort-tag2 {
    margin: auto;
    background-color: #c2f5d0;
    border-collapse: collapse;
    font-size: 13px;
    width: 95%;
}
/*-----順位、全国、などのタグ-----*/
.rank {
    width: 29px;
}
.area {
    width: 30px;
}
.input-cell {
    width: 0px;
}
.col-total-people {
    width: 390px;
}
.col-group-count {
    width: 100px;
}
.col-b-count {
    width: 100px;
}
/*ランキング情報*/
.rank, .area, .col-h-count, .col-total-people, .col-group-count, .col-b-count, .th-18h, .sns, .input-cell {
    text-align: center;
    background-color: #e9eceb;
    border: 1.5px solid #ccc; 
}

/* 検索入力欄のスタイル */
.search-input {
    width: 100%;
    padding: 4px 8px;
    border: 1px solid #0ea078; /* ボタンと同じ緑系 */
    border-radius: 4px;        /* 角を丸く */
    box-sizing: border-box;
    outline: none;
    font-size: 12px;
}

/* 入力欄にフォーカスした時 */
.search-input:focus {
    border-color: #0c8a66;
    box-shadow: 0 0 3px rgba(14, 160, 120, 0.3);
}

/* tableのセルの幅調整（必要に応じて） */
.input-cell {
    min-width: 150px; /* 検索窓が見えやすいように幅を確保 */
    padding: 5px !important;
}

.tag-container th {
    border: 1px solid #ccc; 
    font-size: 13px;
    background-color: #c2f5d0;
    padding: 10px;
    padding-bottom: 20px;
    padding-top: 20px;
}

/*-----ゴルフ場検索の横の余白-----*/
.tag-container input {
}

/*-----トップタグ-----*/
.button-wrapper {
    justify-content: center;
    display: flex;
}
/*-----ボタン-----*/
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
    cursor: pointer;    /* マウスを乗せた時に指マークにする（JavaのCursor.HAND_CURSOR） */
}

/*ボタンアクティブ*/
.button-container button.active {
    background-color: #f7eba2;
}
</style>