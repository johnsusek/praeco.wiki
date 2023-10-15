**Guide**

[Vue 2 to 3](https://v3-migration.vuejs.org/)<br>
[vue-router 3 to 4](https://router.vuejs.org/guide/migration/)<br>
[vuex 3 to 4](https://vuex.vuejs.org/guide/migrating-to-4-0-from-3-x.html)<br>
[vuex to pinia](https://pinia.vuejs.org/cookbook/migration-vuex.html)<br>
[@vue/test-utils 1 to 2](https://test-utils.vuejs.org/migration/)<br>
[Vue CLI 4 to 5](https://cli.vuejs.org/migrations/migrate-from-v4.html#migrate-from-v4)<br>
[webpack 4 to 5](https://webpack.js.org/migrate/5/)<br>
[web-dev-server 3 to 4](https://github.com/webpack/webpack-dev-server/blob/master/migration-v4.md)<br>
[Element 2.x to Element Plus](https://element-plus.org/en-US/guide/migration.html)<br>
[Vuetify upgrade-guide](https://next.vuetifyjs.com/en/getting-started/upgrade-guide/)

**Not required for vue3 support**

- javascript to TypeScript
- OptionsAPI to CompositionAPI<br>
[Vue Composition APIの使い方を解説！Vue2との違いと書き換え](https://kobatech-blog.com/vue-composition-api/)
- webpack 4 to 5
  - [sass-loader](https://www.npmjs.com/package/sass-loader)<br>
    Change 11.0.0 or later(minimum supported webpack version is 5)
- Vue CLI 4 to 5<br>
[Migrate from v4](https://cli.vuejs.org/migrations/migrate-from-v4.html)
- Vue CLI to vite<br>
[Vue CLI から Vite へ移行した時の記録](https://zenn.dev/soumi/articles/d9111b68ef9e64)<br>
[vue-cliをviteに移行する](https://zenn.dev/kazuwombat/articles/9357f6b1ccca8c)<br>
[Vue-CliからViteへ移行する](https://note.com/mizutory/n/n4c67855aca95)<br>
[Vue CLIで作成したプロジェクトをViteに置き換える](https://azukiazusa.dev/blog/vue-cli-vite/)<br>
[Vue CLI で作成した Vuetify アプリを Vite / Vitest に移行する](https://qiita.com/sg0hsmt/items/018d000dc511d3db4f59)<br>
[Vue 2 から 3 へ移行しようとしたらいちばん大変なのが Vuetify 2 から 3 への移行だった話](https://tech.spacely.co.jp/entry/2023/06/30/145133)

**polyfill plugin**

https://www.npmjs.com/package/node-polyfill-webpack-plugin

[Vue 3 - How to add Polyfills to ChainWebpack](https://stackoverflow.com/questions/71495673/vue-3-how-to-add-polyfills-to-chainwebpack)<br>
```sh
npm i node-polyfill-webpack-plugin
```

**migration tools**

[gogo code](https://github.com/thx/gogocode)<br>
[@originjs/vue-codemod](https://github.com/vuejs/vue-codemod)<br>
[webpack-to-vite](https://github.com/originjs/webpack-to-vite)

**Vue Options to Composition API Converter**

[miyaoka/vue-composition-converter](https://github.com/miyaoka/vue-composition-converter)<br>
[kalimahapps/vue-options-to-compositio](https://github.com/kalimahapps/vue-options-to-composition)

**memo**

* [vue](https://www.npmjs.com/package/vue)<br>
Change 3.x<br>
[Vue 3 Migration Guide](https://v3-migration.vuejs.org/)<br>
[Vue3にアップグレードしてフロントエンドを改善した話](https://tech.smartcamp.co.jp/entry/vue3-migration-improve-frontend)<br>
[Vue3&TypeScript導入してよかった点悪かった点](https://tech.hashport.io/2526/)<br>
[VUE2からVUE3への移行-FILTERの廃止を修正](https://nipo-plus-doc.sndbox.jp/tech/vuefilter/index.html)<br>
[Viteに移行した話とVue-demiでVue2と3両対応のコンポーネントを作った話](https://speakerdeck.com/logue/viteniyi-xing-sitahua-tovue-demidevue2to3liang-dui-ying-nokonponentowozuo-tutahua)<br>
[Vue 2の開発を出来るだけVue 3に近づけるための基本テクニック](https://link-and-motivation.hatenablog.com/entry/2022/01/28/131245)<br>
[【Vue 3】Vue 2との違いについて](https://b1san-blog.com/post/vue/vue-3-introduction/)<br>
[スタートアップCTOがVue3とVue2の違い・Vue3の注目機能を分かりやすくまとめ🙌！Vue3の導入を悩んでいるなら必見です](https://www.ragate.co.jp/blog/articles/8232)<br>
[Migrating Vue 2 to Vue 3](https://zenn.dev/shippokun/articles/d14ce4989e3c4f)<br>
[Vue2のプロジェクトをVue3へマイグレーションする](https://zenn.dev/azukiazusa/articles/c8d76eb56f5fd8)<br>
[Vue2 から Vue3 への移行 & Vite 導入の記録](https://qiita.com/ksh-fthr/items/e840ec2ea25f4267a445)<br>
[【Vue.js】2系から3系へのステップアップ](https://qiita.com/nagimaruxxx/items/d7ff44fe29a4430f98f6)<br>
[機能開発を止めずに、500コンポーネント規模の Vue 3 移行を完了させた開発プロセス](https://studist.tech/migration-to-vue-3-4b4c4fad0324)<br>
[Vue 2で書かれた個人プロジェクトをVue 3に書き換えてみた](https://tech.dely.jp/entry/migrate_a_small_project_to_vue3)<br>
[Vue2からVue3への変化と慣れていくためのTips](https://zenn.dev/kata_n/articles/6e5d57a15e96f5)<br>
[Vue2のプロジェクトはVue3に上げるべき…？](https://qiita.com/Yu-kiFujiwara/items/49e57cc113483afe67b0)<br>
[既存のVue.jsプラグインがVue 3で使えない場合の対応](https://qiita.com/laineus/items/2b00aca6aa64a455e556)<br>
[既存のVue.jsプロジェクトをVue 3へ移行したときに必要だった修正まとめ](https://qiita.com/laineus/items/d1f1f7972f521556a788)<br>
[LINE MUSIC のパフォーマンスを向上させた Vue3 マイグレーション](https://engineering.linecorp.com/ja/blog/vue3-migration-with-improved-line-music-performance)

| before|after| files |
|----|----|----| 
| destroyed|unmounted| components/DateTime.vue<br>components/config/ConfigTest.vue<br>ConfigBuilder.vue|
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
|vue-treeselect|0.4.0|vue3-tree-select|| 
|vue-split-panel|1.x|coder-vue3-split-panel|| 
|vue-query-builder|0.6.1|×|Not Vue3 Support<br>https://github.com/nsano-rururu/vue-query-builder/tree/v0.6.1vue3| 
|vue-js-cron|1.0.5|latest|Vue3 Support|

* [vue-router](https://www.npmjs.com/package/vue-router)<br>
Change 4.0.0 or later<br>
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

* [vuex](https://www.npmjs.com/package/vuex)<br>
Change 4.0.0 or later<br>
**store/index.js**

```js
- import VuexPersistence from 'vuex-persist';
- import Vue from 'vue';
- import Vuex from 'vuex';
+ import { VuexPersistence } from 'vuex-persist';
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

* [vue-template-compiler](https://www.npmjs.com/package/vue-template-compiler)<br>
Change @vue/compiler-sfc

* [element-ui](https://www.npmjs.com/package/element-ui)<br>
Change [Element Plus](https://github.com/element-plus/element-plus)<br>
https://element-plus.org/en-US/guide/migration.html<br>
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
      AutoImport({
        resolvers: [ElementPlusResolver()],
      }),
      // add
      Components({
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
      require('unplugin-icons/webpack')({ /* options */ }),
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

- Notification.error({
-   message: err.toString(),
-   title: 'Internal error',
-   duration: 0
- });

+ ElNotification({
+   message: err.toString(),
+   title: 'Internal error',
+   duration: 0,
+   type: 'error',
+ });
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

* [@vue/eslint-config-airbnb](https://www.npmjs.com/package/@vue/eslint-config-airbnb)<br>
  - v6.0.0 is supporting eslint 8

* [eslint-plugin-vue](https://www.npmjs.com/package/eslint-plugin-vue)<br>
Change 7.0.0 or later

* [vue-at](https://www.npmjs.com/package/vue-at)<br>
Change 3.0.0-alpha.2

* [vue-echarts](https://www.npmjs.com/package/vue-echarts)<br>
Vue 3 Support

* [vuex-persist](https://www.npmjs.com/package/vuex-persist)<br>
Vue 3 Support

* [emoji-mart-vue-fast](https://www.npmjs.com/package/emoji-mart-vue-fast)<br>
```vue
- import { Picker, EmojiIndex } from 'emoji-mart-vue-fast';
+ import { Picker, EmojiIndex } from 'emoji-mart-vue-fast/src';
```

* [vue-json-pretty](https://www.npmjs.com/package/vue-json-pretty)<br>
Change 2.0.0 or later

* [vue-prism-component](https://www.npmjs.com/package/vue-prism-component)<br>
Change 2.0.0 or later

* [@fortawesome/vue-fontawesome](https://www.npmjs.com/package/@fortawesome/vue-fontawesome)<br>
Change 3.0.0 or later

* [@vue/test-utils](https://www.npmjs.com/package/@vue/test-utils)
Change 2.0.0 or later<br>
[Migrating from Vue Test Utils v1](https://test-utils.vuejs.org/migration/)

* [vue-query-builder](https://www.npmjs.com/package/vue-query-builder)<br>
**Not Vue3 Support**<br>
Fork and plan to support vue3<br>
https://github.com/nsano-rururu/vue-query-builder

* [vue-native-websocket](https://www.npmjs.com/package/vue-native-websocket)<br>
**Not Vue3 Support**<br>
Change to [vue-native-websocket-vue3](https://www.npmjs.com/package/vue-native-websocket-vue3)

* [@riophae/vue-treeselect](https://www.npmjs.com/package/@riophae/vue-treeselect)<br>
**Not Vue3 Support**<br>
  - Change [vue3-treeselect](https://github.com/megafetis/vue3-treeselect)
   <br>or<br>
  - Can use https://element-plus.org/en-US/component/tree-select.html for tree selection
   <br>or<br>
  - [vue3-tree-select](https://github.com/hacfins/vue3-tree-select)

* [vue-split-panel](https://www.npmjs.com/package/vue-split-panel)<br>
**Not Vue3 Support**<br>
Change to [coder-vue3-split-panel](https://github.com/luqizheng/coder-vue3-split-panel)

* [vue-js-cron](https://github.com/abichinger/vue-js-cron)<br>
Change vue-js-cron@latest 


```sh
[Vue warn]: Property "value" was accessed during render but is not defined on instance. 
  at <NavTree style= 
Object { padding: "10px" }
 > 
  at <SplitArea size=20 min-size=0 style= 
Object { background: "#f8f8fb" }
 > 
  at <Split style= 
Object { height: "calc(100% - 48px)" }
 onOnDragEnd=fn<bound onDragEnd> > 
  at <App> [vue.runtime.esm-bundler.js:1458](webpack://praeco/node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js?fe26)
[Vue warn]: (deprecation COMPONENT_V_MODEL) v-model usage on component has changed in Vue 3. Component that expects to work with v-model should now use the "modelValue" prop and emit the "update:modelValue" event. You can update the usage and then opt-in to Vue 3 behavior on a per-component basis with `compatConfig: { COMPONENT_V_MODEL: false }`.
  Details: https://v3-migration.vuejs.org/breaking-changes/v-model.html 
  at <VueTreeselect ref="tree" modelValue=undefined onUpdate:modelValue=fn  ... > [vue.runtime.esm-bundler.js:1458](webpack://praeco/node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js?fe26)
[Vue warn]: (deprecation WATCH_ARRAY) "watch" option or vm.$watch on an array value will no longer trigger on array mutation unless the "deep" option is specified. If current usage is intended, you can disable the compat behavior and suppress this warning with:

  configureCompat({ WATCH_ARRAY: false })

  Details: https://v3-migration.vuejs.org/breaking-changes/watch.html 
  at <VueTreeselect ref="tree" multiple=false clearable=false  ... > 
  at <NavTree style= 
Object { padding: "10px" }
 > 
  at <SplitArea size=20 min-size=0 style= 
Object { background: "#f8f8fb" }
 > 
  at <Split style= 
Object { height: "calc(100% - 48px)" }
 onOnDragEnd=fn<bound onDragEnd> > 
  at <App> [vue.runtime.esm-bundler.js:1458](webpack://praeco/node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js?fe26)
[Vue warn]: (deprecation COMPONENT_FUNCTIONAL) Functional component <vue-treeselect--hidden-fields> should be defined as a plain function in Vue 3. The "functional" option has been removed. NOTE: Before migrating to use plain functions for functional components, first make sure that all async components usage have been migrated and its compat behavior has been disabled.
  Details: https://v3-migration.vuejs.org/breaking-changes/functional-components.html 
  at <VueTreeselect ref="tree" multiple=false clearable=false  ... > 
  at <NavTree style= 
Object { padding: "10px" }
 > 
  at <SplitArea size=20 min-size=0 style= 
Object { background: "#f8f8fb" }
 > 
  at <Split style= 
Object { height: "calc(100% - 48px)" }
 onOnDragEnd=fn<bound onDragEnd> > 
  at <App> [vue.runtime.esm-bundler.js:1458](webpack://praeco/node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js?fe26)
Object { name: "praeco", level: 50, err: {…}, levelName: "error", msg: "instance is undefined", time: Date Tue Sep 05 2023 01:12:59 GMT+0900 (日本標準時), src: "webpack-internal:///./src/main.js:234:63", v: 1 }
[index.m.js:1](webpack://praeco/node_modules/browser-bunyan/lib/index.m.js?6282)
render@webpack-internal:///./node_modules/@tanbo800/vue3-treeselect/dist/vue3-treeselect.common.js:3362:9
Func@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:5125:12
renderComponentRoot@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:2856:30
componentUpdateFn@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8833:46
run@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:587:19
setupRenderEffect/instance.update@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8967:51
setupRenderEffect@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8975:5
mountComponent@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8741:22
processComponent@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8693:23
patch@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8181:27
mountChildren@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8425:12
mountElement@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8332:20
processElement@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8297:19
patch@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8169:25
componentUpdateFn@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8840:16
run@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:587:19
setupRenderEffect/instance.update@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8967:51
setupRenderEffect@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8975:5
mountComponent@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8741:22
processComponent@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8693:23
patch@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8181:27
mountChildren@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8425:12
processFragment@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8640:20
patch@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8155:24
componentUpdateFn@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8840:16
run@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:587:19
setupRenderEffect/instance.update@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8967:51
setupRenderEffect@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8975:5
mountComponent@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8741:22
processComponent@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8693:23
patch@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8181:27
mountChildren@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8425:12
processFragment@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8640:20
patch@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8155:24
mountChildren@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8425:12
mountElement@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8332:20
processElement@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8297:19
patch@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8169:25
componentUpdateFn@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8840:16
run@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:587:19
setupRenderEffect/instance.update@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8967:51
setupRenderEffect@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8975:5
mountComponent@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8741:22
processComponent@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8693:23
patch@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8181:27
mountChildren@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8425:12
processFragment@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8640:20
patch@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8155:24
mountChildren@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8425:12
mountElement@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8332:20
processElement@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8297:19
patch@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8169:25
componentUpdateFn@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8840:16
run@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:587:19
setupRenderEffect/instance.update@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8967:51
setupRenderEffect@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8975:5
mountComponent@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8741:22
processComponent@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8693:23
patch@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8181:27
mountChildren@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8425:12
mountElement@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8332:20
processElement@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8297:19
patch@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8169:25
componentUpdateFn@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8840:16
run@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:587:19
setupRenderEffect/instance.update@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8967:51
setupRenderEffect@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8975:5
mountComponent@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8741:22
processComponent@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8693:23
patch@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:8181:27
render@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:9494:12
mount@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:6894:19
createApp/app.mount@webpack-internal:///./node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js:12525:24
startApp@webpack-internal:///./src/main.js:312:7
@webpack-internal:///./src/main.js:320:11
[index.m.js:1](webpack://praeco/node_modules/browser-bunyan/lib/index.m.js?6282)
TypeError: instance is undefined
    render vue3-treeselect.common.js:3362
    Func vue.runtime.esm-bundler.js:4979
    renderComponentRoot vue.runtime.esm-bundler.js:2710
    componentUpdateFn vue.runtime.esm-bundler.js:8710
    run vue.runtime.esm-bundler.js:429
    update vue.runtime.esm-bundler.js:8844
    setupRenderEffect vue.runtime.esm-bundler.js:8852
    mountComponent vue.runtime.esm-bundler.js:8618
    processComponent vue.runtime.esm-bundler.js:8570
    patch vue.runtime.esm-bundler.js:8045
    mountChildren vue.runtime.esm-bundler.js:8289
    mountElement vue.runtime.esm-bundler.js:8196
    processElement vue.runtime.esm-bundler.js:8161
    patch vue.runtime.esm-bundler.js:8033
    componentUpdateFn vue.runtime.esm-bundler.js:8717
    run vue.runtime.esm-bundler.js:429
    update vue.runtime.esm-bundler.js:8844
    setupRenderEffect vue.runtime.esm-bundler.js:8852
    mountComponent vue.runtime.esm-bundler.js:8618
    processComponent vue.runtime.esm-bundler.js:8570
    patch vue.runtime.esm-bundler.js:8045
    mountChildren vue.runtime.esm-bundler.js:8289
    processFragment vue.runtime.esm-bundler.js:8504
    patch vue.runtime.esm-bundler.js:8019
    componentUpdateFn vue.runtime.esm-bundler.js:8717
    run vue.runtime.esm-bundler.js:429
    update vue.runtime.esm-bundler.js:8844
    setupRenderEffect vue.runtime.esm-bundler.js:8852
    mountComponent vue.runtime.esm-bundler.js:8618
    processComponent vue.runtime.esm-bundler.js:8570
    patch vue.runtime.esm-bundler.js:8045
    mountChildren vue.runtime.esm-bundler.js:8289
    processFragment vue.runtime.esm-bundler.js:8504
    patch vue.runtime.esm-bundler.js:8019
    mountChildren vue.runtime.esm-bundler.js:8289
    mountElement vue.runtime.esm-bundler.js:8196
    processElement vue.runtime.esm-bundler.js:8161
    patch vue.runtime.esm-bundler.js:8033
    componentUpdateFn vue.runtime.esm-bundler.js:8717
    run vue.runtime.esm-bundler.js:429
    update vue.runtime.esm-bundler.js:8844
    setupRenderEffect vue.runtime.esm-bundler.js:8852
    mountComponent vue.runtime.esm-bundler.js:8618
    processComponent vue.runtime.esm-bundler.js:8570
    patch vue.runtime.esm-bundler.js:8045
    mountChildren vue.runtime.esm-bundler.js:8289
    processFragment vue.runtime.esm-bundler.js:8504
    patch vue.runtime.esm-bundler.js:8019
    mountChildren vue.runtime.esm-bundler.js:8289
    mountElement vue.runtime.esm-bundler.js:8196
    processElement vue.runtime.esm-bundler.js:8161
    patch vue.runtime.esm-bundler.js:8033
    componentUpdateFn vue.runtime.esm-bundler.js:8717
    run vue.runtime.esm-bundler.js:429
    update vue.runtime.esm-bundler.js:8844
    setupRenderEffect vue.runtime.esm-bundler.js:8852
    mountComponent vue.runtime.esm-bundler.js:8618
    processComponent vue.runtime.esm-bundler.js:8570
    patch vue.runtime.esm-bundler.js:8045
    mountChildren vue.runtime.esm-bundler.js:8289
    mountElement vue.runtime.esm-bundler.js:8196
    processElement vue.runtime.esm-bundler.js:8161
    patch vue.runtime.esm-bundler.js:8033
    componentUpdateFn vue.runtime.esm-bundler.js:8717
    run vue.runtime.esm-bundler.js:429
    update vue.runtime.esm-bundler.js:8844
    setupRenderEffect vue.runtime.esm-bundler.js:8852
    mountComponent vue.runtime.esm-bundler.js:8618
    processComponent vue.runtime.esm-bundler.js:8570
    patch vue.runtime.esm-bundler.js:8045
    render vue.runtime.esm-bundler.js:9371
    mount vue.runtime.esm-bundler.js:6752
    mount vue.runtime.esm-bundler.js:12418
    startApp main.js:235
    <anonymous> main.js:245
 null render function [main.js:145](webpack://praeco/src/main.js?fbea)
[Vue warn]: (deprecation WATCH_ARRAY) (2) 
  at <ElNotification message="TypeError: instance is undefined" title="Internal error" duration=0  ... > [vue.runtime.esm-bundler.js:1458](webpack://praeco/node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js?fe26)
[Vue warn]: (deprecation INSTANCE_ATTRS_CLASS_STYLE) Component <ElIcon> has `inheritAttrs: false` but is relying on class/style fallthrough from parent. In Vue 3, class/style are now included in $attrs and will no longer fallthrough when inheritAttrs is false. If you are already using v-bind="$attrs" on component root it should render the same end result. If you are binding $attrs to a non-root element and expecting class/style to fallthrough on root, you will need to now manually bind them on root via :class="$attrs.class".
  Details: https://v3-migration.vuejs.org/breaking-changes/attrs-includes-class-style.html 
  at <ElIcon key=0 class="el-notification__icon el-notification--error" > 
  at <BaseTransition onBeforeLeave=fn<onClose> onAfterLeave=fn appear=false  ... > 
  at <Transition name="el-notification-fade" onBeforeLeave=fn<onClose> onAfterLeave=fn  ... > 
  at <ElNotification message="TypeError: instance is undefined" title="Internal error" duration=0  ... > [vue.runtime.esm-bundler.js:1458](webpack://praeco/node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js?fe26)
[Vue warn]: (deprecation RENDER_FUNCTION) Vue 3's render function API has changed. You can opt-in to the new API with:

  configureCompat({ RENDER_FUNCTION: false })

  (This can also be done per-component via the "compatConfig" option.)
  Details: https://v3-migration.vuejs.org/breaking-changes/render-function-api.html 
  at <VueTreeselectControl ref="control" > 
  at <VueTreeselect ref="tree" multiple=false clearable=false  ... > 
  at <NavTree style= 
Object { padding: "10px" }
 > 
  at <SplitArea size=20 min-size=0 style= 
Object { background: "#f8f8fb" }
 > 
  at <Split style= 
Object { height: "calc(100% - 48px)" }
 onOnDragEnd=fn<bound onDragEnd> > 
  at <App> [vue.runtime.esm-bundler.js:1458](webpack://praeco/node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js?fe26)
[Vue warn]: (deprecation RENDER_FUNCTION) (2) 
  at <VueTreeselectSingleValue ref="value-container" > 
  at <VueTreeselectControl ref="control" > 
  at <VueTreeselect ref="tree" multiple=false clearable=false  ... > 
  at <NavTree style= 
Object { padding: "10px" }
 > 
  at <SplitArea size=20 min-size=0 style= 
Object { background: "#f8f8fb" }
 > 
  at <Split style= 
Object { height: "calc(100% - 48px)" }
 onOnDragEnd=fn<bound onDragEnd> > 
  at <App> [vue.runtime.esm-bundler.js:1458](webpack://praeco/node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js?fe26)
[Vue warn]: (deprecation RENDER_FUNCTION) (3) 
  at <VueTreeselectPlaceholder> 
  at <VueTreeselectSingleValue ref="value-container" > 
  at <VueTreeselectControl ref="control" > 
  at <VueTreeselect ref="tree" multiple=false clearable=false  ... > 
  at <NavTree style= 
Object { padding: "10px" }
 > 
  at <SplitArea size=20 min-size=0 style= 
Object { background: "#f8f8fb" }
 > 
  at <Split style= 
Object { height: "calc(100% - 48px)" }
 onOnDragEnd=fn<bound onDragEnd> > 
  at <App> [vue.runtime.esm-bundler.js:1458](webpack://praeco/node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js?fe26)
[Vue warn]: (deprecation RENDER_FUNCTION) (4) 
  at <VueTreeselectInput ref="input" > 
  at <VueTreeselectSingleValue ref="value-container" > 
  at <VueTreeselectControl ref="control" > 
  at <VueTreeselect ref="tree" multiple=false clearable=false  ... > 
  at <NavTree style= 
Object { padding: "10px" }
 > 
  at <SplitArea size=20 min-size=0 style= 
Object { background: "#f8f8fb" }
 > 
  at <Split style= 
Object { height: "calc(100% - 48px)" }
 onOnDragEnd=fn<bound onDragEnd> > 
  at <App> [vue.runtime.esm-bundler.js:1458](webpack://praeco/node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js?fe26)
[Vue warn]: (deprecation RENDER_FUNCTION) (5) 
  at <VueTreeselectMenu key=1 ref="menu" > 
  at <VueTreeselect ref="tree" multiple=false clearable=false  ... > 
  at <NavTree style= 
Object { padding: "10px" }
 > 
  at <SplitArea size=20 min-size=0 style= 
Object { background: "#f8f8fb" }
 > 
  at <Split style= 
Object { height: "calc(100% - 48px)" }
 onOnDragEnd=fn<bound onDragEnd> > 
  at <App> [vue.runtime.esm-bundler.js:1458](webpack://praeco/node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js?fe26)
1 [vue3-treeselect.common.js:2796](webpack://praeco/node_modules/@tanbo800/vue3-treeselect/dist/vue3-treeselect.common.js?42ca)
SplitArea 2 [vue3-split-panel.es.js:296](webpack://praeco/node_modules/coder-vue3-split-panel/dist/vue3-split-panel.es.js?6787)
[Vue warn]: Property "value" was accessed during render but is not defined on instance. 
  at <NavTree style= 
Object { padding: "10px" }
 > 
  at <SplitArea size=20 min-size=0 style= 
Object { background: "#f8f8fb" }
 > 
  at <Split style= 
Object { height: "calc(100% - 48px)" }
 onOnDragEnd=fn<bound onDragEnd> > 
  at <App> [vue.runtime.esm-bundler.js:1458](webpack://praeco/node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js?fe26)
[Vue warn]: (deprecation RENDER_FUNCTION) (6) 
  at <VueTreeselectOption node= 
Object { id: "_rules", label: "Rules", level: 0, ancestors: [], index: (1) […], parentNode: null, lowerCased: {…}, nestedSearchLabel: "rules", isDisabled: false, canSelectChildrenEvenIfDisabled: undefined, … }
 key="_rules" > 
  at <VueTreeselectMenu key=1 ref="menu" > 
  at <VueTreeselect ref="tree" multiple=false clearable=false  ... > 
  at <NavTree style= 
Object { padding: "10px" }
 > 
  at <SplitArea size=20 min-size=0 style= 
Object { background: "#f8f8fb" }
 > 
  at <Split style= 
Object { height: "calc(100% - 48px)" }
 onOnDragEnd=fn<bound onDragEnd> > 
  at <App> [vue.runtime.esm-bundler.js:1458](webpack://praeco/node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js?fe26)
[Vue warn]: (deprecation WATCH_ARRAY) (3) 
  at <ElTable data= 
Array []
 empty-text="" > 
  at <Alerts> 
  at <Home style= 
Object { padding: "10px" }
 onVnodeUnmounted=fn<onVnodeUnmounted> ref=Ref< undefined > > 
  at <RouterView key="/" style= 
Object { padding: "10px" }
 > 
  at <SplitArea size=80 > 
  at <Split style= 
Object { height: "calc(100% - 48px)" }
 onOnDragEnd=fn<bound onDragEnd> > 
  at <App> [vue.runtime.esm-bundler.js:1458](webpack://praeco/node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js?fe26)
[Vue warn]: (deprecation COMPONENT_ASYNC) Async component <hColgroup> should be explicitly created via `defineAsyncComponent()` in Vue 3. Plain functions will be treated as functional components in non-compat build. If you have already migrated all async component usage and intend to use plain functions for functional components, you can disable the compat behavior and suppress this warning with:

  configureCompat({ COMPONENT_ASYNC: false })

  Details: https://v3-migration.vuejs.org/breaking-changes/async-components.html 
  at <ElTable data= 
Array []
 empty-text="" > 
  at <Alerts> 
  at <Home style= 
Object { padding: "10px" }
 onVnodeUnmounted=fn<onVnodeUnmounted> ref=Ref< undefined > > 
  at <RouterView key="/" style= 
Object { padding: "10px" }
 > 
  at <SplitArea size=80 > 
  at <Split style= 
Object { height: "calc(100% - 48px)" }
 onOnDragEnd=fn<bound onDragEnd> > 
  at <App> [vue.runtime.esm-bundler.js:1458](webpack://praeco/node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js?fe26)
[Vue warn]: (deprecation RENDER_FUNCTION) (7) 
  at <ElTableColumn label="Alert sent" width="100" > 
  at <ElTable data= 
Array []
 empty-text="" > 
  at <Alerts> 
  at <Home style= 
Object { padding: "10px" }
 onVnodeUnmounted=fn<onVnodeUnmounted> ref=Ref< undefined > > 
  at <RouterView key="/" style= 
Object { padding: "10px" }
 > 
  at <SplitArea size=80 > 
  at <Split style= 
Object { height: "calc(100% - 48px)" }
 onOnDragEnd=fn<bound onDragEnd> > 
  at <App> [vue.runtime.esm-bundler.js:1458](webpack://praeco/node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js?fe26)
[Vue warn]: (deprecation RENDER_FUNCTION) (8) 
  at <ElTableHeader ref="tableHeaderRef" border=false default-sort=undefined  ... > 
  at <ElTable data= 
Array []
 empty-text="" > 
  at <Alerts> 
  at <Home style= 
Object { padding: "10px" }
 onVnodeUnmounted=fn<onVnodeUnmounted> ref=Ref< undefined > > 
  at <RouterView key="/" style= 
Object { padding: "10px" }
 > 
  at <SplitArea size=80 > 
  at <Split style= 
Object { height: "calc(100% - 48px)" }
 onOnDragEnd=fn<bound onDragEnd> > 
  at <App> [vue.runtime.esm-bundler.js:1458](webpack://praeco/node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js?fe26)
[Vue warn]: (deprecation WATCH_ARRAY) (4) 
  at <ElScrollbar ref="scrollBarRef" view-style= 
Object { display: "inline-block", verticalAlign: "middle" }
 wrap-style= 
Object {  }
  ... > 
  at <ElTable data= 
Array []
 empty-text="" > 
  at <Alerts> 
  at <Home style= 
Object { padding: "10px" }
 onVnodeUnmounted=fn<onVnodeUnmounted> ref=Ref< undefined > > 
  at <RouterView key="/" style= 
Object { padding: "10px" }
 > 
  at <SplitArea size=80 > 
  at <Split style= 
Object { height: "calc(100% - 48px)" }
 onOnDragEnd=fn<bound onDragEnd> > 
  at <App> [vue.runtime.esm-bundler.js:1458](webpack://praeco/node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js?fe26)
[Vue warn]: (deprecation RENDER_FUNCTION) (9) 
  at <ElTableBody context= 
Object { uid: 46, vnode: {…}, type: {…}, parent: {…}, appContext: {…}, root: {…}, next: null, subTree: {…}, effect: {…}, update: update()
, … }
 highlight=false row-class-name=undefined  ... > 
  at <ElScrollbar ref="scrollBarRef" view-style= 
Object { display: "inline-block", verticalAlign: "middle" }
 wrap-style= 
Object {  }
  ... > 
  at <ElTable data= 
Array []
 empty-text="" > 
  at <Alerts> 
  at <Home style= 
Object { padding: "10px" }
 onVnodeUnmounted=fn<onVnodeUnmounted> ref=Ref< undefined > > 
  at <RouterView key="/" style= 
Object { padding: "10px" }
 > 
  at <SplitArea size=80 > 
  at <Split style= 
Object { height: "calc(100% - 48px)" }
 onOnDragEnd=fn<bound onDragEnd> > 
  at <App> [vue.runtime.esm-bundler.js:1458](webpack://praeco/node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js?fe26)
[Vue warn]: (deprecation WATCH_ARRAY) (5) 
  at <Thumb move=0 ratio=1 size="0"  ... > 
  at <Bar key=0 ref_key="barRef" ref=Ref< undefined >  ... > 
  at <ElScrollbar ref="scrollBarRef" view-style= 
Object { display: "inline-block", verticalAlign: "middle" }
 wrap-style= 
Object {  }
  ... > 
  at <ElTable data= 
Array []
 empty-text="" > 
  at <Alerts> 
  at <Home style= 
Object { padding: "10px" }
 onVnodeUnmounted=fn<onVnodeUnmounted> ref=Ref< undefined > > 
  at <RouterView key="/" style= 
Object { padding: "10px" }
 > 
  at <SplitArea size=80 > 
  at <Split style= 
Object { height: "calc(100% - 48px)" }
 onOnDragEnd=fn<bound onDragEnd> > 
  at <App> [vue.runtime.esm-bundler.js:1458](webpack://praeco/node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js?fe26)
[Vue warn]: (deprecation WATCH_ARRAY) (6) [vue.runtime.esm-bundler.js:1458](webpack://praeco/node_modules/@vue/compat/dist/vue.runtime.esm-bundler.js?fe26)

​
```