**Guide**

[Vue 2 to 3](https://v3-migration.vuejs.org/)  
[vue-router 3 to 4](https://router.vuejs.org/guide/migration/)  
[vuex 3 to 4](https://vuex.vuejs.org/guide/migrating-to-4-0-from-3-x.html)  
[vuex to pinia](https://pinia.vuejs.org/cookbook/migration-vuex.html)  
[@vue/test-utils 1 to 2](https://test-utils.vuejs.org/migration/)  
[Vue CLI 4 to 5](https://cli.vuejs.org/migrations/migrate-from-v4.html#migrate-from-v4)  
[webpack 4 to 5](https://webpack.js.org/migrate/5/)  
[web-dev-server 3 to 4](https://github.com/webpack/webpack-dev-server/blob/master/migration-v4.md)  
[Element 2.x to Element Plus](https://element-plus.org/en-US/guide/migration.html)  
[Vuetify upgrade-guide](https://next.vuetifyjs.com/en/getting-started/upgrade-guide/)

**Not required for vue3 support**

- javascript to TypeScript
- OptionsAPI to CompositionAPI  
[Vue Composition APIの使い方を解説！Vue2との違いと書き換え](https://kobatech-blog.com/vue-composition-api/)
- webpack 4 to 5
  - [sass-loader](https://www.npmjs.com/package/sass-loader)  
    Change 11.0.0 or later(minimum supported webpack version is 5)
- Vue CLI 4 to 5  
[Migrate from v4](https://cli.vuejs.org/migrations/migrate-from-v4.html)
- Vue CLI to vite  
[Vue CLI から Vite へ移行した時の記録](https://zenn.dev/soumi/articles/d9111b68ef9e64)  
[vue-cliをviteに移行する](https://zenn.dev/kazuwombat/articles/9357f6b1ccca8c)  
[Vue-CliからViteへ移行する](https://note.com/mizutory/n/n4c67855aca95)  
[Vue CLIで作成したプロジェクトをViteに置き換える](https://azukiazusa.dev/blog/vue-cli-vite/)  
[Vue CLI で作成した Vuetify アプリを Vite / Vitest に移行する](https://qiita.com/sg0hsmt/items/018d000dc511d3db4f59)  
[Vue 2 から 3 へ移行しようとしたらいちばん大変なのが Vuetify 2 から 3 への移行だった話](https://tech.spacely.co.jp/entry/2023/06/30/145133)
[Vue2.7→Vue3へ移行](https://qiita.com/hasesiu/items/e3b0d40cd8339d697323)  

**polyfill plugin**

https://www.npmjs.com/package/node-polyfill-webpack-plugin

[Vue 3 - How to add Polyfills to ChainWebpack](https://stackoverflow.com/questions/71495673/vue-3-how-to-add-polyfills-to-chainwebpack)  
```sh
npm i node-polyfill-webpack-plugin
```

**migration tools**

[gogo code](https://github.com/thx/gogocode)  
[@originjs/vue-codemod](https://github.com/vuejs/vue-codemod)  
[webpack-to-vite](https://github.com/originjs/webpack-to-vite)

**Vue Options to Composition API Converter**

[miyaoka/vue-composition-converter](https://github.com/miyaoka/vue-composition-converter)  
[fazulk/vue-composition-converter](https://github.com/fazulk/vue-composition-converter)  
[kalimahapps/vue-options-to-compositio](https://github.com/kalimahapps/vue-options-to-composition)  

**Bring <script setup> to Vue 2**

[unplugin-vue2-script-setup](https://github.com/unplugin/unplugin-vue2-script-setup)

**memo**

* [vue](https://www.npmjs.com/package/vue)  
Change 3.x  
[Vue 3 Migration Guide](https://v3-migration.vuejs.org/)  
[MedPeerをVue 3にアップデートしました](https://tech.medpeer.co.jp/entry/2023/12/27/165000)  
[Vue3 に向けて取り組み続けていること](https://tech.medpeer.co.jp/entry/2022/12/23/100000)  
[Vue3にアップグレードしてフロントエンドを改善した話](https://tech.smartcamp.co.jp/entry/vue3-migration-improve-frontend)  
[Vue3&TypeScript導入してよかった点悪かった点](https://tech.hashport.io/2526/)  
[VUE2からVUE3への移行-FILTERの廃止を修正](https://nipo-plus-doc.sndbox.jp/tech/vuefilter/index.html)  
[Viteに移行した話とVue-demiでVue2と3両対応のコンポーネントを作った話](https://speakerdeck.com/logue/viteniyi-xing-sitahua-tovue-demidevue2to3liang-dui-ying-nokonponentowozuo-tutahua)  
[Vue 2の開発を出来るだけVue 3に近づけるための基本テクニック](https://link-and-motivation.hatenablog.com/entry/2022/01/28/131245)  
[【Vue 3】Vue 2との違いについて](https://b1san-blog.com/post/vue/vue-3-introduction/)  
[スタートアップCTOがVue3とVue2の違い・Vue3の注目機能を分かりやすくまとめ🙌！Vue3の導入を悩んでいるなら必見です](https://www.ragate.co.jp/blog/articles/8232)  
[Migrating Vue 2 to Vue 3](https://zenn.dev/shippokun/articles/d14ce4989e3c4f)  
[Vue2のプロジェクトをVue3へマイグレーションする](https://zenn.dev/azukiazusa/articles/c8d76eb56f5fd8)  
[Vue2 から Vue3 への移行 & Vite 導入の記録](https://qiita.com/ksh-fthr/items/e840ec2ea25f4267a445)  
[【Vue.js】2系から3系へのステップアップ](https://qiita.com/nagimaruxxx/items/d7ff44fe29a4430f98f6)  
[機能開発を止めずに、500コンポーネント規模の Vue 3 移行を完了させた開発プロセス](https://studist.tech/migration-to-vue-3-4b4c4fad0324)  
[Vue 2で書かれた個人プロジェクトをVue 3に書き換えてみた](https://tech.dely.jp/entry/migrate_a_small_project_to_vue3)  
[Vue2からVue3への変化と慣れていくためのTips](https://zenn.dev/kata_n/articles/6e5d57a15e96f5)  
[Vue2のプロジェクトはVue3に上げるべき…？](https://qiita.com/Yu-kiFujiwara/items/49e57cc113483afe67b0)  
[既存のVue.jsプラグインがVue 3で使えない場合の対応](https://qiita.com/laineus/items/2b00aca6aa64a455e556)  
[既存のVue.jsプロジェクトをVue 3へ移行したときに必要だった修正まとめ](https://qiita.com/laineus/items/d1f1f7972f521556a788)  
[LINE MUSIC のパフォーマンスを向上させた Vue3 マイグレーション](https://engineering.linecorp.com/ja/blog/vue3-migration-with-improved-line-music-performance)  
[破壊的変更を乗り越えてVue3移行達成した話](https://tech.stockmark.co.jp/blog/anews_vue3/)  
[ラボルで実施した、Vue2→Vue3移行手順と注意点を公開します！](https://blog.labol.co.jp/entry/vue3-migration-guide-and-considerations)  
[いかにして600個以上のコンポーネントがあったVue2を約1ヶ月でVue3に置き換えたか](https://note.com/dev_makuake/n/n0af433e5c153)  
[Vue2→Vue3に移行した話](https://note.com/okuyama_unilabo/n/neba05251616f#2014f5ea-7ae6-46bc-9a8b-7c279576ea0a)  
[Vue2からVue3への移行](https://qiita.com/curus-m/items/d27e95ffaaaa95b3100e)  
[Vue2からVue3への移行手順](https://qiita.com/curus-m/items/d27e95ffaaaa95b3100e)  
[Vue2からVue3への変更例](https://qiita.com/kenji123/items/7f2cef96d653a19754f0)  
[Vue２系からVue3系へバージョンアップ](https://qiita.com/Maro1027/items/3122a6e374f501e26514)

| before|after| files |
|----|----|----| 
| destroyed|unmounted| components/DateTime.vue  components/config/ConfigTest.vue  ConfigBuilder.vue|
|v-slot:reference|#reference||
|v-slot:option-label|#option-label||
|v-slot:label|#label||
|v-slot:embeddedItem|#embeddedItem||
|v-slot="scope"|#default="scope"||
|@click.native|@click||
|@submit.native.prevent|@submit.prevent||
|:visible.sync|v-model:visible||
|@paste.native|@paste||
|emits: ['input']|emits: ['update:modelValue'],||
|this.$emit('input', |this.$emit('update:modelValue',||

**package**

| name|vue2| vue3 |memo|
|----|----|----|----|
|vue|2.7.14|3.x||
|vue-router|3.x|4.x|Vue 3 Support|
|vuex|3.x|4.x|Vue 3 Support|
|vue-template-compiler|2.7.14|@vue/compiler-sfc|Vue 3 Support|
|vue-loader|15.x|16.x or 17.x|Vue 3 Support|
|@vue/cli-service|5.0.8|5.0.8|4.5.0 or later|
|@vue/cli-plugin-babel|5.0.8|5.0.8|4.5.0 or later|
|@vue/cli-plugin-eslint|5.0.8|5.0.8|4.5.0 or later|
|@vue/cli-plugin-unit-mocha|5.0.8|5.0.8|4.5.0 or later|
|@vue/eslint-config-airbnb|6.x|9.x||
|@vue/test-utils|1.x|2.0.0 or later|Vue 3 Support| 
|eslint|8.x|8.x||
|webpack|5.x|5.x||
|node-sass|9.x|node-sass 9.x or sass||
|eslint-plugin-vue|9.x|9.x|7.0.0 or later|
|element-ui|2.x|element-plus|Vue 3 Support|
|vue-at|2.5.1|3.0.0-alpha.2|Vue 3 Support|
|vue-echarts|6.6.1|6.6.1|Vue 3 Support|
|vuex-persist|3.1.3|3.1.3|Vue 3 Support|
|emoji-mart-vue-fast|15.0.0|15.0.0|Vue 3 Support|
|vue-json-pretty|1.x|2.0.0 or later|Vue 3 Support|
|vue-prism-component|1.x|2.0.0 or later|Vue 3 Support|
|@fortawesome/vue-fontawesome|2.x|3.0.0 or later|Vue 3 Support| 
|vue-native-websocket|2.0.15|vue-native-websocket-vue3|| 
|vue-treeselect|0.4.0|@tanbo800/vue3-treeselect|| 
|vue-split-panel|1.x|coder-vue3-split-panel|| 
|vue-query-builder|0.6.1|×|Not Vue3 Support  https://github.com/nsano-rururu/vue-query-builder/tree/v0.6.1vue3| 
|vue-js-cron|1.0.5|latest|Vue3 Support|

* [vue-router](https://www.npmjs.com/package/vue-router)  
Change 4.0.0 or later  
**router.js**

```js
- import Router from 'vue-router';
+ import { createRouter, createWebHistory } from 'vue-router';

- export default new Router({
-  mode: 'history',
-  base: process.env.BASE_URL,
+ const router = createRouter({
+   history: createWebHistory(process.env.BASE_URL),
・
・
・
});
+ export default router;
```

* [vuex](https://www.npmjs.com/package/vuex)  
Change 4.0.0 or later  
**store/index.js**

```js
import VuexPersistence from 'vuex-persist';
- import Vuex from 'vuex';
+ import { createStore } from 'vuex';
import configs from './configs';
import server from './server';
import metadata from './metadata';
import appconfig from './appconfig';
import elastalert from './elastalert';
import config from './config';
import ui from './ui';

- Vue.use(Vuex);

const vuexLocal = new VuexPersistence({
  storage: window.localStorage,
  reducer: state => ({ ui: state.ui }),
  key: 'praeco-vuex'
});

- export default new Vuex.Store({
+ export default createStore({
  modules: {
    configs,
    server,
    metadata,
    appconfig,
    elastalert,
    config,
    ui
  },
  plugins: [vuexLocal.plugin]
});
```

* [vue-template-compiler](https://www.npmjs.com/package/vue-template-compiler)  
Change @vue/compiler-sfc

* [element-ui](https://www.npmjs.com/package/element-ui)  
Change [Element Plus](https://github.com/element-plus/element-plus)  
https://element-plus.org/en-US/guide/migration.html  
[Element Plus Breaking Changes (English version) #5658](https://github.com/element-plus/element-plus/discussions/5658)

```sh
npm install -D unplugin-vue-components unplugin-auto-import
```

vue.config.js

```js
const AutoImport = require('unplugin-auto-import/webpack'); // add
const Components = require('unplugin-vue-components/webpack'); // add
const { ElementPlusResolver } = require('unplugin-vue-components/resolvers'); // add

    plugins: [
      
      // add
      AutoImport.default({
        resolvers: [ElementPlusResolver()],
      }),
      // add
      Components.default({
        resolvers: [ElementPlusResolver()],
      }),
    ],
```
```sh
npm install @element-plus/icons-vue
npm i -D unplugin-icons
```

https://github.com/antfu/unplugin-icons

vue.config.js
```js
// vue.config.js
module.exports = {
  configureWebpack: {
    plugins: [
      require('unplugin-icons/webpack').default({ /* options */ }),
    ],
  },
}
```


```vue
- icon="el-icon-arrow-right"
+ :icon="ElIconArrowRight"

- icon="el-icon-arrow-down"
+ :icon="ElIconArrowDown"

+ import {
+   ArrowRight as ElIconArrowRight,
+   ArrowDown as ElIconArrowDown,
+ } from '@element-plus/icons-vue';

- icon="el-icon-delete"
+ :icon="ElIconDelete"

+ import { Delete as ElIconDelete } from '@element-plus/icons-vue';
```

```vue
- <i v-if="!testPopoverVisible" class="el-icon-caret-bottom el-icon-right" />
+ <el-icon v-if="!testPopoverVisible" class="el-icon-right"><el-icon-caret-bottom /></el-icon>

- <i v-if="testPopoverVisible" class="el-icon-caret-top el-icon-right" />
+ <el-icon v-if="testPopoverVisible" class="el-icon-right"><el-icon-caret-top /></el-icon>

- <i class="el-icon-loading" />
+ <el-icon><el-icon-loading /></el-icon>

- <el-button icon="el-icon-edit" plain type="primary">
+ <el-button :icon="ElIconEdit" plain type="primary">

- <el-button icon="el-icon-plus" plain type="primary">
+ <el-button :icon="ElIconPlus" plain type="primary">

+ import {
+   Plus as ElIconPlus,  
+   Edit as ElIconEdit,
+   Delete as ElIconDelete,
+ } from '@element-plus/icons-vue';  

- <el-button icon="el-icon-delete" plain type="danger" @click="showDeleteConfirm">
+ <el-button :icon="ElIconDelete" plain type="danger" @click="showDeleteConfirm">

- <i v-if="!silencePopoverVisible" class="el-icon-caret-bottom el-icon-right" />
+ <el-icon v-if="!silencePopoverVisible" class="el-icon-right">
+   <el-icon-caret-bottom />
+ </el-icon>

- <i v-if="silencePopoverVisible" class="el-icon-caret-top el-icon-right" />
+ <el-icon v-if="silencePopoverVisible" class="el-icon-right">
+   <el-icon-caret-top />
+ </el-icon>

- <i v-if="!silencePopoverVisible" class="el-icon-caret-bottom el-icon-right" />
- <i v-if="silencePopoverVisible" class="el-icon-caret-top el-icon-right" />
+ <el-icon v-if="!silencePopoverVisible" class="el-icon-right">
+   <el-icon-caret-bottom />
+ </el-icon>
+ <el-icon v-if="silencePopoverVisible" class="el-icon-right">
+   <el-icon-caret-top />
+ </el-icon>

- icon="el-icon-time" />
+ :icon="ElIconClock" />

- icon="el-icon-edit"
+ :icon="ElIconEdit"

+ import {
+   CaretBottom as ElIconCaretBottom,
+   CaretTop as ElIconCaretTop,  
+   Loading as ElIconLoading,  
+   Clock as ElIconClock,
+ } from '@element-plus/icons-vue';  

+ components: {  
+   ElIconCaretBottom,
+   ElIconCaretTop,
+   ElIconLoading,
+ },
```

ElNotification

```vue
- import { Notification } from 'element-ui';
+ import { ElNotification } from 'element-plus';

- Vue.config.errorHandler = function(err, vm, info) {
+ app.config.errorHandler = function(err, vm, info) {
  logger().error(err);

  console.error(err, vm, info);

- Notification.error({
+ ElNotification({
    message: err.toString(),
    title: 'Internal error',
-    duration: 0
+   duration: 0,
+   type: 'error'
  });
};
```


el-time-select

```vue
-  :picker-options="{
-    start: '00:00',
-    step: '00:15',
-    end: '23:59'
-  }"
+  start="00:00"
+  step="00:15"
+  end="23:59"
```

* [@vue/eslint-config-airbnb](https://www.npmjs.com/package/@vue/eslint-config-airbnb)  
  - v6.0.0 is supporting eslint 8

* [eslint-plugin-vue](https://www.npmjs.com/package/eslint-plugin-vue)  
Change 7.0.0 or later

* [vue-at](https://www.npmjs.com/package/vue-at)  
Change 3.0.0-alpha.2

* [vue-echarts](https://www.npmjs.com/package/vue-echarts)  
Vue 3 Support

* [vuex-persist](https://www.npmjs.com/package/vuex-persist)  
Vue 3 Support

* [emoji-mart-vue-fast](https://www.npmjs.com/package/emoji-mart-vue-fast)  
```vue
- import { Picker, Emoji, EmojiIndex } from 'emoji-mart-vue-fast';
+ import { Picker, Emoji, EmojiIndex } from 'emoji-mart-vue-fast/src';
```

* [vue-json-pretty](https://www.npmjs.com/package/vue-json-pretty)  
Change 2.0.0 or later

* [vue-prism-component](https://www.npmjs.com/package/vue-prism-component)  
Change 2.0.0 or later

* [@fortawesome/vue-fontawesome](https://www.npmjs.com/package/@fortawesome/vue-fontawesome)  
Change 3.0.0 or later

* [@vue/test-utils](https://www.npmjs.com/package/@vue/test-utils)
Change 2.0.0 or later  
[Migrating from Vue Test Utils v1](https://test-utils.vuejs.org/migration/)

* [vue-query-builder](https://www.npmjs.com/package/vue-query-builder)  
**Not Vue3 Support**  
Fork and plan to support vue3  
https://github.com/nsano-rururu/vue-query-builder

* [vue-native-websocket](https://www.npmjs.com/package/vue-native-websocket)  
**Not Vue3 Support**  
Change to [vue-native-websocket-vue3](https://www.npmjs.com/package/vue-native-websocket-vue3)

* [@riophae/vue-treeselect](https://www.npmjs.com/package/@riophae/vue-treeselect)  
**Not Vue3 Support**  
  - Change [@tanbo800/vue3-treeselect](https://www.npmjs.com/package/@tanbo800/vue3-treeselect)
     or  
  - Change [@r2rka/vue3-treeselect](https://www.npmjs.com/package/@r2rka/vue3-treeselect)
     or
  - https://element-plus.org/en-US/component/tree-select.html  

* [vue-split-panel](https://www.npmjs.com/package/vue-split-panel)  
**Not Vue3 Support**  
Change to [coder-vue3-split-panel](https://github.com/luqizheng/coder-vue3-split-panel)

* [vue-js-cron](https://github.com/abichinger/vue-js-cron)  
Change vue-js-cron@latest 


