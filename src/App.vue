<template>
    <!--HTML部分-->
  <div id="app">
    <form @submit.prevent="addTodo">
      <!--
      @submit: 「送信ボタンが押された時」や「入力欄でEnterキーが叩かれた時」に発動します。
      .prevent: これが重要！HTMLのフォームは普通、送信するとページを丸ごと読み込み直してしまいます（リロード）。
      それを**「阻止（prevent）」**して、ページを切り替えずにJavaScriptの処理だけを実行させます。
      ="addTodo": 送信された時に、あなたが作った addTodo メソッドを呼び出します。
      -->
      <input v-model="newTodo" required placeholder="type new todo">
        <!--
        ここは「入力欄」の設定です。
        v-model="newTodo": 入力欄の文字と、JavaScript側の newTodo という変数を**「合体（同期）」**させています。
        キーボードで打てば変数の中身が変わり、変数の中身を空にすれば入力欄も空になります。
        required HTML標準の機能で、空っぽのまま追加ボタンを押そうとすると、
        「入力してください」とブラウザが警告してくれます。
        -->  
      <button>Add Todo</button>
        <!--
        <form> の中にあるボタンは、特に何も書かなくても**「送信ボタン（submitボタン）」**として扱われます。
        なので、このボタンをクリックすると、1行目の @submit が反応して addTodo が動き出す、という仕組みです
        -->
      <button type="button" @click="allRemoveTodo()">All remove</button>
    </form>

    <ul>
      <li v-for="todo in filteredTodos" :key="todo.id">
        <input type="checkbox" v-model="todo.done">
        
        <button @click="removeTodo(todo)">X</button>
        <span :class="{done : todo.done }">{{ todo.text }}</span>
        <!--
        一言でいうと、「データの状態（doneがtrueかfalseか）に合わせて、HTMLのクラス（見た目）を自動で付け外しする」**という仕組みです
        -->
      </li>
    </ul>
    <button @click="hideCompleted = !hideCompleted">
      {{ hideCompleted ? 'show all' : 'hide conmpleted' }}
      <!--
        条件 ? A（本当のとき） : B（嘘のとき）
      -->
    </button>
  </div>
</template>

<script>

let id = 0
// JavaScript部分
export default {
  data() {
    return {
      newTodo: '',
      hideCompleted: false,
      todos: [
        { id: id++, text: 'Learn HTML', done: true },
        { id: id++, text: 'Learn JavaScript', done: true },
        { id: id++, text: 'Learn Vue', done: false }
      ]
    }
  },

  computed: {
    filteredTodos() {
      return this.hideCompleted
        ? this.todos.filter((t) => !t.done)
        : this.todos
    }
  },
  methods: {
    addTodo() {
      //pushはJSで配列にオブジェクトを追加するためのメソッド
      this.todos.push({ id: id++, text: this.newTodo, done: false})
      this.newTodo = ''
    },
    removeTodo(todo) {
      this.todos = this.todos.filter((t) => t !== todo)
      /*  ↑↑↑
      this.todos.filter(...)
      todos リストを一人ずつ「ふるい」にかけます。
      (t) => ...
      t は、リストの中にいるメモたち一人ひとりの仮の名前です。
      t !== todo（ここが重要！）
      これは**「チェック中のメモ（t）は、消したいメモ（todo）と違いますか？」**という条件です。
      違う場合（True）： 合格！新しいリストに残ります。
      同じ場合（F
      */
    },
    allRemoveTodo() {
      this.todos = []
    }
  }
}
</script>

<style scoped>
/*CSS部分*/
.done {
  text-decoration: line-through;
}

</style>