  <script setup>
  import { ref } from 'vue';
  import RankingView from './RankingPage/RankingView.vue';

  const sidebarItems = ref([
    { label: 'E' },
    { label: '1' },
    { label: '2' },
  ]);
  </script>

  <template>
    <div class="outer-frame">
      <div class="sidebar-container">
          <aside class="sidebar">
            <section v-for="item in sidebarItems" :key="item.label">
              <h2>{{ item.label }}</h2>
            </section>
          </aside>
        </div>
      <div class="inner-screen">
        <div class="page-header">
        </div>
        <RankingView/>
      </div>  
    </div>
  </template>

  <style scoped>
  .inner-screen {
    background-color: #e0f1e5;
    flex: 1;
    border-radius: 10px;
  }

  .outer-frame {
    display: flex;
    min-height: 95vh;
    margin: 2.5vh 20px; /* 左右にも少し余白（JavaのInsets相当） */
    gap: 20px;          /* ★サイドバーとスクリーンの間の隙間 */
  }
  /*-----サイドバー-----*/
  .sidebar-container {
    font-size: 10px;
  }
  .page-header {
    width: 90%;
    margin: 0 auto;
  }

  .sidebar section {
    text-align: center;
    width: 100%;
  }
  </style>

  <style>
  html, body {
    margin: 0;
    padding: 0;
    width: 100%;
    height: 100%;
    background-color: #0d6a4f;
  }
  </style>