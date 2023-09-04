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
```
~~import {~~<br>
~~ArrowRight as ElIconArrowRight,~~<br>
~~ArrowDown as ElIconArrowDown,~~<br>
~~} from '@element-plus/icons-vue';~~<br>
```
- icon="el-icon-delete"
+ :icon="ElIconDelete"
```
~~+ import { Delete as ElIconDelete } from '@element-plus/icons-vue';~~  

```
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
```
~~import {~~<br>  
~~Plus as ElIconPlus,~~<br>  
~~Edit as ElIconEdit,~~<br>  
~~Delete as ElIconDelete,~~<br>  
~~} from '@element-plus/icons-vue';~~<br>  
```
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
```
~~import {~~<br>  
~~CaretBottom as ElIconCaretBottom,~~<br>  
~~CaretTop as ElIconCaretTop,~~<br>  
~~Loading as ElIconLoading,~~<br>  
~~Clock as ElIconClock,~~<br>
~~} from '@element-plus/icons-vue';~~<br>  

~~components: {~~<br>  
~~ElIconCaretBottom,~~<br>  
~~ElIconCaretTop,~~<br>  
~~ElIconLoading,~~<br>
~~ElIconClock,~~<br>
~~},~~<br>
```
- import { Notification } from 'element-ui';
+ import { ElNotification } from 'element-plus';

- Notification.error({
+ ElNotification.error({

el-time-select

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
 WARNING  Compiled with 32 warnings                                                                                                                                                                                                    1:01:47

 warning  in ./src/router.js

export 'use' (imported as 'Vue') was not found in 'vue' (possible exports: BaseTransition, BaseTransitionPropsValidators, Comment, EffectScope, Fragment, KeepAlive, ReactiveEffect, Static, Suspense, Teleport, Text, Transition, TransitionGroup, VueElement, assertNumber, callWithAsyncErrorHandling, callWithErrorHandling, camelize, capitalize, cloneVNode, compatUtils, computed, configureCompat, createApp, createBlock, createCommentVNode, createElementBlock, createElementVNode, createHydrationRenderer, createPropsRestProxy, createRenderer, createSSRApp, createSlots, createStaticVNode, createTextVNode, createVNode, customRef, default, defineAsyncComponent, defineComponent, defineCustomElement, defineEmits, defineExpose, defineModel, defineOptions, defineProps, defineSSRCustomElement, defineSlots, devtools, effect, effectScope, getCurrentInstance, getCurrentScope, getTransitionRawChildren, guardReactiveProps, h, handleError, hasInjectionContext, hydrate, initCustomFormatter, initDirectivesForSSR, inject, isMemoSame, isProxy, isReactive, isReadonly, isRef, isRuntimeOnly, isShallow, isVNode, markRaw, mergeDefaults, mergeModels, mergeProps, nextTick, normalizeClass, normalizeProps, normalizeStyle, onActivated, onBeforeMount, onBeforeUnmount, onBeforeUpdate, onDeactivated, onErrorCaptured, onMounted, onRenderTracked, onRenderTriggered, onScopeDispose, onServerPrefetch, onUnmounted, onUpdated, openBlock, popScopeId, provide, proxyRefs, pushScopeId, queuePostFlushCb, reactive, readonly, ref, registerRuntimeCompiler, render, renderList, renderSlot, resolveComponent, resolveDirective, resolveDynamicComponent, resolveFilter, resolveTransitionHooks, setBlockTracking, setDevtoolsHook, setTransitionHooks, shallowReactive, shallowReadonly, shallowRef, ssrContextKey, ssrUtils, stop, toDisplayString, toHandlerKey, toHandlers, toRaw, toRef, toRefs, toValue, transformVNodeArgs, triggerRef, unref, useAttrs, useCssModule, useCssVars, useModel, useSSRContext, useSlots, useTransitionState, vModelCheckbox, vModelDynamic, vModelRadio, vModelSelect, vModelText, vShow, version, warn, watch, watchEffect, watchPostEffect, watchSyncEffect, withAsyncContext, withCtx, withDefaults, withDirectives, withKeys, withMemo, withModifiers, withScopeId)

 warning  in ./src/router.js

export 'default' (imported as 'Router') was not found in 'vue-router' (possible exports: NavigationFailureType, RouterLink, RouterView, START_LOCATION, createMemoryHistory, createRouter, createRouterMatcher, createWebHashHistory, createWebHistory, isNavigationFailure, loadRouteLocation, matchedRouteKey, onBeforeRouteLeave, onBeforeRouteUpdate, parseQuery, routeLocationKey, routerKey, routerViewLocationKey, stringifyQuery, useLink, useRoute, useRouter, viewDepthKey)

 warning  in ./src/components/config/ConfigCondition.vue?vue&type=template&id=743b89c8&scoped=true

Module Warning (from ./node_modules/vue-loader/dist/templateLoader.js):
(deprecation COMPILER_NATIVE_TEMPLATE) <template> with no special directives will render as a native template element instead of its inner content in Vue 3.
291|          </span>
292|        </template>
293|        <template>
   |        ^^^^^^^^^^
294|          <!-- native modifier has been removed, please confirm whether the function has been affected  -->
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
295|          <el-form
   |  ^^^^^^^^^^^^^^^^
296|            ref="blacklist"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
297|            :model="$store.state.config.match"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
298|            label-position="top"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
299|            style="width: 360px"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
300|            @submit.prevent>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
301|            <el-form-item
   |  ^^^^^^^^^^^^^^^^^^^^^^^
302|              v-for="(entry, index) in blacklist"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
303|              :key="index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
304|              :prop="'blacklist.' + index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
305|              class="el-form-item-list"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
306|              label=""
   |  ^^^^^^^^^^^^^^^^^^^^
307|              required>
   |  ^^^^^^^^^^^^^^^^^^^^^
308|              <el-row :gutter="5" justify="space-between">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
309|                <el-col :span="20">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
310|                  <el-input
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
311|                    v-model="blacklist[index]"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
312|                    placeholder="Keyword"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
313|                    @input="(val) => updateBlacklist(val, index)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
314|                </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
315|                <el-col :span="4">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
316|                  <el-button
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
317|                    type="danger"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
318|                    :icon="ElIconDelete"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
319|                    circle
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
320|                    plain
   |  ^^^^^^^^^^^^^^^^^^^^^^^
321|                    @click="removeBlacklistEntry(entry)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
322|                </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
323|              </el-row>
   |  ^^^^^^^^^^^^^^^^^^^^^
324|            </el-form-item>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
325|          </el-form>
   |  ^^^^^^^^^^^^^^^^^^
326|  
   |  ^
327|          <el-button class="m-n-sm" @click="addBlacklistEntry">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
328|            Add keyword
   |  ^^^^^^^^^^^^^^^^^^^^^
329|          </el-button>
   |  ^^^^^^^^^^^^^^^^^^^^
330|        </template>
   |  ^^^^^^^^^^^^^^^^^

 warning  in ./src/components/config/ConfigCondition.vue?vue&type=template&id=743b89c8&scoped=true

Module Warning (from ./node_modules/vue-loader/dist/templateLoader.js):
(deprecation COMPILER_NATIVE_TEMPLATE) <template> with no special directives will render as a native template element instead of its inner content in Vue 3.
340|          </span>
341|        </template>
342|        <template>
   |        ^^^^^^^^^^
343|          <!-- native modifier has been removed, please confirm whether the function has been affected  -->
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
344|          <el-form
   |  ^^^^^^^^^^^^^^^^
345|            ref="whitelist"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
346|            :model="$store.state.config.match"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
347|            label-position="top"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
348|            style="width: 360px"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
349|            @submit.prevent>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
350|            <el-form-item
   |  ^^^^^^^^^^^^^^^^^^^^^^^
351|              v-for="(entry, index) in whitelist"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
352|              :key="index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
353|              :prop="'whitelist.' + index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
354|              required
   |  ^^^^^^^^^^^^^^^^^^^^
355|              class="el-form-item-list"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
356|              label="">
   |  ^^^^^^^^^^^^^^^^^^^^^
357|              <el-row :gutter="5" justify="space-between">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
358|                <el-col :span="20">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
359|                  <el-input
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
360|                    v-model="whitelist[index]"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
361|                    placeholder="Keyword"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
362|                    @input="(val) => updateWhitelist(val, index)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
363|                </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
364|                <el-col :span="4">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
365|                  <el-button
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
366|                    type="danger"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
367|                    :icon="ElIconDelete"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
368|                    circle
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
369|                    plain
   |  ^^^^^^^^^^^^^^^^^^^^^^^
370|                    @click.prevent="removeWhitelistEntry(entry)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
371|                </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
372|              </el-row>
   |  ^^^^^^^^^^^^^^^^^^^^^
373|            </el-form-item>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
374|          </el-form>
   |  ^^^^^^^^^^^^^^^^^^
375|  
   |  ^
376|          <el-button class="m-n-sm" @click="addWhitelistEntry">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
377|            Add keyword
   |  ^^^^^^^^^^^^^^^^^^^^^
378|          </el-button>
   |  ^^^^^^^^^^^^^^^^^^^^
379|        </template>
   |  ^^^^^^^^^^^^^^^^^

 warning  in ./src/components/config/ConfigKibanaDiscover.vue?vue&type=template&id=0c854768

Module Warning (from ./node_modules/vue-loader/dist/templateLoader.js):
(deprecation COMPILER_NATIVE_TEMPLATE) <template> with no special directives will render as a native template element instead of its inner content in Vue 3.
58 |            </span>
59 |          </template>
60 |          <template>
   |          ^^^^^^^^^^
61 |            <!-- native modifier has been removed, please confirm whether the function has been affected  -->
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
62 |            <el-form
   |  ^^^^^^^^^^^^^^^^^^
63 |              ref="kibanaDiscoverColumns"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
64 |              :model="$store.state.config.alert"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
65 |              label-position="top"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
66 |              style="width: 360px"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
67 |              @submit.prevent>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
68 |              <el-form-item
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
69 |                v-for="(entry, index) in kibanaDiscoverColumns"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
70 |                :key="index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
71 |                :prop="'kibanaDiscoverColumns.' + index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
72 |                :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
73 |                class="el-form-item-list"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
74 |                label=""
   |  ^^^^^^^^^^^^^^^^^^^^^^
75 |                required>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
76 |                <el-row :gutter="5" justify="space-between">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
77 |                  <el-col :span="20">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
78 |                    <el-input
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^
79 |                      v-model="kibanaDiscoverColumns[index]"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
80 |                      :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
81 |                      placeholder="Keyword"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
82 |                      @input="(val) => updateKibanaDiscoverColumns(val, index)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
83 |                  </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
84 |                  <el-col :span="4">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
85 |                    <el-button
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
86 |                      :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
87 |                      type="danger"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
88 |                      :icon="ElIconDelete"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
89 |                      circle
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
90 |                      plain
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
91 |                      @click="removeKibanaDiscoverColumnsEntry(entry)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
92 |                  </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
93 |                </el-row>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
94 |              </el-form-item>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^
95 |            </el-form>
   |  ^^^^^^^^^^^^^^^^^^^^
96 |  
   |  ^
97 |            <el-button :disabled="viewOnly" class="m-n-sm" @click="addKibanaDiscoverColumnsEntry">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
98 |              Add keyword
   |  ^^^^^^^^^^^^^^^^^^^^^^^
99 |            </el-button>
   |  ^^^^^^^^^^^^^^^^^^^^^^
100|          </template>
   |  ^^^^^^^^^^^^^^^^^^^

 warning  in ./src/components/config/alert/ConfigAlertAlerta.vue?vue&type=template&id=087ddb0f

Module Warning (from ./node_modules/vue-loader/dist/templateLoader.js):
(deprecation COMPILER_NATIVE_TEMPLATE) <template> with no special directives will render as a native template element instead of its inner content in Vue 3.
60 |          </span>
61 |        </template>
62 |        <template>
   |        ^^^^^^^^^^
63 |          <!-- native modifier has been removed, please confirm whether the function has been affected  -->
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
64 |          <el-form
   |  ^^^^^^^^^^^^^^^^
65 |            ref="alertaTags"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
66 |            :model="$store.state.config.alert"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
67 |            label-position="top"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
68 |            style="width: 360px"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
69 |            @submit.prevent>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
70 |            <el-form-item
   |  ^^^^^^^^^^^^^^^^^^^^^^^
71 |              v-for="(entry, index) in alertaTags"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
72 |              :key="index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
73 |              :prop="'alertaTags.' + index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
74 |              :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
75 |              class="el-form-item-list"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
76 |              label=""
   |  ^^^^^^^^^^^^^^^^^^^^
77 |              required>
   |  ^^^^^^^^^^^^^^^^^^^^^
78 |              <el-row :gutter="5" justify="space-between">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
79 |                <el-col :span="20">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
80 |                  <el-input
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
81 |                    v-model="alertaTags[index]"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
82 |                    :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
83 |                    placeholder="Tags"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
84 |                    @input="(val) => updateAlertaTags(val, index)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
85 |                </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
86 |                <el-col :span="4">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
87 |                  <el-button
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
88 |                    :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
89 |                    type="danger"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
90 |                    :icon="ElIconDelete"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
91 |                    circle
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
92 |                    plain
   |  ^^^^^^^^^^^^^^^^^^^^^^^
93 |                    @click="removeAlertaTagsEntry(entry)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
94 |                </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
95 |              </el-row>
   |  ^^^^^^^^^^^^^^^^^^^^^
96 |            </el-form-item>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
97 |          </el-form>
   |  ^^^^^^^^^^^^^^^^^^
98 |  
   |  ^
99 |          <el-button :disabled="viewOnly" class="m-n-sm" @click="addAlertaTagsEntry">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
100|            Add Tags
   |  ^^^^^^^^^^^^^^^^^^
101|          </el-button>
   |  ^^^^^^^^^^^^^^^^^^^^
102|        </template>
   |  ^^^^^^^^^^^^^^^^^

 warning  in ./src/components/config/alert/ConfigAlertAlerta.vue?vue&type=template&id=087ddb0f

Module Warning (from ./node_modules/vue-loader/dist/templateLoader.js):
(deprecation COMPILER_NATIVE_TEMPLATE) <template> with no special directives will render as a native template element instead of its inner content in Vue 3.
163|          </span>
164|        </template>
165|        <template>
   |        ^^^^^^^^^^
166|          <!-- native modifier has been removed, please confirm whether the function has been affected  -->
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
167|          <el-form
   |  ^^^^^^^^^^^^^^^^
168|            ref="alertaService"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
169|            :model="$store.state.config.alert"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
170|            label-position="top"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
171|            style="width: 360px"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
172|            @submit.prevent>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
173|            <el-form-item
   |  ^^^^^^^^^^^^^^^^^^^^^^^
174|              v-for="(entry, index) in alertaService"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
175|              :key="index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
176|              :prop="'alertaService.' + index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
177|              :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
178|              class="el-form-item-list"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
179|              label=""
   |  ^^^^^^^^^^^^^^^^^^^^
180|              required>
   |  ^^^^^^^^^^^^^^^^^^^^^
181|              <el-row :gutter="5" justify="space-between">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
182|                <el-col :span="20">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
183|                  <el-input
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
184|                    v-model="alertaService[index]"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
185|                    :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
186|                    placeholder="Tags"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
187|                    @input="(val) => updatealertaService(val, index)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
188|                </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
189|                <el-col :span="4">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
190|                  <el-button
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
191|                    :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
192|                    type="danger"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
193|                    :icon="ElIconDelete"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
194|                    circle
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
195|                    plain
   |  ^^^^^^^^^^^^^^^^^^^^^^^
196|                    @click="removealertaServiceEntry(entry)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
197|                </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
198|              </el-row>
   |  ^^^^^^^^^^^^^^^^^^^^^
199|            </el-form-item>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
200|          </el-form>
   |  ^^^^^^^^^^^^^^^^^^
201|  
   |  ^
202|          <el-button :disabled="viewOnly" class="m-n-sm" @click="addalertaServiceEntry">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
203|            Add Services
   |  ^^^^^^^^^^^^^^^^^^^^^^
204|          </el-button>
   |  ^^^^^^^^^^^^^^^^^^^^
205|        </template>
   |  ^^^^^^^^^^^^^^^^^

 warning  in ./src/components/config/alert/ConfigAlertAlerta.vue?vue&type=template&id=087ddb0f

Module Warning (from ./node_modules/vue-loader/dist/templateLoader.js):
(deprecation COMPILER_NATIVE_TEMPLATE) <template> with no special directives will render as a native template element instead of its inner content in Vue 3.
215|          </span>
216|        </template>
217|        <template>
   |        ^^^^^^^^^^
218|          <!-- native modifier has been removed, please confirm whether the function has been affected  -->
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
219|          <el-form
   |  ^^^^^^^^^^^^^^^^
220|            ref="alertaCorrelate"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
221|            :model="$store.state.config.alert"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
222|            label-position="top"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
223|            style="width: 360px"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
224|            @submit.prevent>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
225|            <el-form-item
   |  ^^^^^^^^^^^^^^^^^^^^^^^
226|              v-for="(entry, index) in alertaCorrelate"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
227|              :key="index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
228|              :prop="'alertaCorrelate.' + index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
229|              :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
230|              class="el-form-item-list"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
231|              label=""
   |  ^^^^^^^^^^^^^^^^^^^^
232|              required>
   |  ^^^^^^^^^^^^^^^^^^^^^
233|              <el-row :gutter="5" justify="space-between">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
234|                <el-col :span="20">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
235|                  <el-input
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
236|                    v-model="alertaCorrelate[index]"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
237|                    :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
238|                    placeholder="Correlates"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
239|                    @input="(val) => updatealertaCorrelate(val, index)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
240|                </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
241|                <el-col :span="4">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
242|                  <el-button
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
243|                    :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
244|                    type="danger"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
245|                    :icon="ElIconDelete"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
246|                    circle
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
247|                    plain
   |  ^^^^^^^^^^^^^^^^^^^^^^^
248|                    @click="removealertaCorrelateEntry(entry)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
249|                </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
250|              </el-row>
   |  ^^^^^^^^^^^^^^^^^^^^^
251|            </el-form-item>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
252|          </el-form>
   |  ^^^^^^^^^^^^^^^^^^
253|  
   |  ^
254|          <el-button :disabled="viewOnly" class="m-n-sm" @click="addalertaCorrelateEntry">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
255|            Add Correlates
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
256|          </el-button>
   |  ^^^^^^^^^^^^^^^^^^^^
257|        </template>
   |  ^^^^^^^^^^^^^^^^^

 warning  in ./src/components/config/alert/ConfigAlertAlerta.vue?vue&type=template&id=087ddb0f

Module Warning (from ./node_modules/vue-loader/dist/templateLoader.js):
(deprecation COMPILER_NATIVE_TEMPLATE) <template> with no special directives will render as a native template element instead of its inner content in Vue 3.
267|          </span>
268|        </template>
269|        <template>
   |        ^^^^^^^^^^
270|          <!-- native modifier has been removed, please confirm whether the function has been affected  -->
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
271|          <el-form
   |  ^^^^^^^^^^^^^^^^
272|            ref="alertaAttributesKeys"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
273|            :model="$store.state.config.alert"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
274|            label-position="top"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
275|            style="width: 360px"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
276|            @submit.prevent>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
277|            <el-form-item
   |  ^^^^^^^^^^^^^^^^^^^^^^^
278|              v-for="(entry, index) in alertaAttributesKeys"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
279|              :key="index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
280|              :prop="'alertaAttributesKeys.' + index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
281|              :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
282|              class="el-form-item-list"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
283|              label=""
   |  ^^^^^^^^^^^^^^^^^^^^
284|              required>
   |  ^^^^^^^^^^^^^^^^^^^^^
285|              <el-row :gutter="5" justify="space-between">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
286|                <el-col :span="20">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
287|                  <el-input
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
288|                    v-model="alertaAttributesKeys[index]"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
289|                    :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
290|                    placeholder="AttributesKeys"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
291|                    @input="(val) => updatealertaAttributesKeys(val, index)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
292|                </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
293|                <el-col :span="4">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
294|                  <el-button
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
295|                    :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
296|                    type="danger"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
297|                    :icon="ElIconDelete"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
298|                    circle
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
299|                    plain
   |  ^^^^^^^^^^^^^^^^^^^^^^^
300|                    @click="removealertaAttributesKeysEntry(entry)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
301|                </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
302|              </el-row>
   |  ^^^^^^^^^^^^^^^^^^^^^
303|            </el-form-item>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
304|          </el-form>
   |  ^^^^^^^^^^^^^^^^^^
305|  
   |  ^
306|          <el-button :disabled="viewOnly" class="m-n-sm" @click="addalertaAttributesKeysEntry">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
307|            Add AttributesKeys
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
308|          </el-button>
   |  ^^^^^^^^^^^^^^^^^^^^
309|        </template>
   |  ^^^^^^^^^^^^^^^^^

 warning  in ./src/components/config/alert/ConfigAlertAlerta.vue?vue&type=template&id=087ddb0f

Module Warning (from ./node_modules/vue-loader/dist/templateLoader.js):
(deprecation COMPILER_NATIVE_TEMPLATE) <template> with no special directives will render as a native template element instead of its inner content in Vue 3.
319|          </span>
320|        </template>
321|        <template>
   |        ^^^^^^^^^^
322|          <!-- native modifier has been removed, please confirm whether the function has been affected  -->
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
323|          <el-form
   |  ^^^^^^^^^^^^^^^^
324|            ref="alertaAttributesValues"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
325|            :model="$store.state.config.alert"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
326|            label-position="top"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
327|            style="width: 360px"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
328|            @submit.prevent>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
329|            <el-form-item
   |  ^^^^^^^^^^^^^^^^^^^^^^^
330|              v-for="(entry, index) in alertaAttributesValues"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
331|              :key="index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
332|              :prop="'alertaAttributesValues.' + index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
333|              :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
334|              class="el-form-item-list"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
335|              label=""
   |  ^^^^^^^^^^^^^^^^^^^^
336|              required>
   |  ^^^^^^^^^^^^^^^^^^^^^
337|              <el-row :gutter="5" justify="space-between">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
338|                <el-col :span="20">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
339|                  <el-input
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
340|                    v-model="alertaAttributesValues[index]"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
341|                    :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
342|                    placeholder="AttributesValues"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
343|                    @input="(val) => updatealertaAttributesValues(val, index)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
344|                </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
345|                <el-col :span="4">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
346|                  <el-button
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
347|                    :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
348|                    type="danger"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
349|                    :icon="ElIconDelete"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
350|                    circle
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
351|                    plain
   |  ^^^^^^^^^^^^^^^^^^^^^^^
352|                    @click="removealertaAttributesValuesEntry(entry)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
353|                </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
354|              </el-row>
   |  ^^^^^^^^^^^^^^^^^^^^^
355|            </el-form-item>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
356|          </el-form>
   |  ^^^^^^^^^^^^^^^^^^
357|  
   |  ^
358|          <el-button :disabled="viewOnly" class="m-n-sm" @click="addalertaAttributesValuesEntry">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
359|            Add AttributesValues
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
360|          </el-button>
   |  ^^^^^^^^^^^^^^^^^^^^
361|        </template>
   |  ^^^^^^^^^^^^^^^^^

 warning  in ./src/components/config/alert/ConfigAlertCommand.vue?vue&type=template&id=56dc9b9e

Module Warning (from ./node_modules/vue-loader/dist/templateLoader.js):
(deprecation COMPILER_NATIVE_TEMPLATE) <template> with no special directives will render as a native template element instead of its inner content in Vue 3.
10 |          </span>
11 |        </template>
12 |        <template>
   |        ^^^^^^^^^^
13 |          <!-- native modifier has been removed, please confirm whether the function has been affected  -->
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
14 |          <el-form
   |  ^^^^^^^^^^^^^^^^
15 |            ref="command"
   |  ^^^^^^^^^^^^^^^^^^^^^^^
16 |            :model="$store.state.config.alert"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
17 |            label-position="top"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
18 |            style="width: 360px"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
19 |            @submit.prevent>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
20 |            <el-form-item
   |  ^^^^^^^^^^^^^^^^^^^^^^^
21 |              v-for="(entry, index) in command"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
22 |              :key="index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
23 |              :prop="'command.' + index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
24 |              :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
25 |              class="el-form-item-list"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
26 |              label=""
   |  ^^^^^^^^^^^^^^^^^^^^
27 |              required>
   |  ^^^^^^^^^^^^^^^^^^^^^
28 |              <el-row :gutter="5" justify="space-between">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
29 |                <el-col :span="20">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
30 |                  <el-input
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
31 |                    v-model="command[index]"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
32 |                    :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
33 |                    placeholder="Commands"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
34 |                    @input="(val) => updateCommand(val, index)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
35 |                </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
36 |                <el-col :span="4">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
37 |                  <el-button
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
38 |                    :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
39 |                    type="danger"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
40 |                    :icon="ElIconDelete"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
41 |                    circle
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
42 |                    plain
   |  ^^^^^^^^^^^^^^^^^^^^^^^
43 |                    @click="removeCommandEntry(entry)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
44 |                </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
45 |              </el-row>
   |  ^^^^^^^^^^^^^^^^^^^^^
46 |            </el-form-item>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
47 |          </el-form>
   |  ^^^^^^^^^^^^^^^^^^
48 |  
   |  ^
49 |          <el-button :disabled="viewOnly" class="m-n-sm" @click="addCommandEntry">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
50 |            Add Command
   |  ^^^^^^^^^^^^^^^^^^^^^
51 |          </el-button>
   |  ^^^^^^^^^^^^^^^^^^^^
52 |        </template>
   |  ^^^^^^^^^^^^^^^^^

 warning  in ./src/components/config/alert/ConfigAlertGoogleChat.vue?vue&type=template&id=8595ca8a

Module Warning (from ./node_modules/vue-loader/dist/templateLoader.js):
(deprecation COMPILER_NATIVE_TEMPLATE) <template> with no special directives will render as a native template element instead of its inner content in Vue 3.
10 |          </span>
11 |        </template>
12 |        <template>
   |        ^^^^^^^^^^
13 |          <!-- native modifier has been removed, please confirm whether the function has been affected  -->
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
14 |          <el-form
   |  ^^^^^^^^^^^^^^^^
15 |            ref="googleChatWebhookUrl"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
16 |            :model="$store.state.config.alert"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
17 |            label-position="top"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
18 |            style="width: 360px"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
19 |            @submit.prevent>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
20 |            <el-form-item
   |  ^^^^^^^^^^^^^^^^^^^^^^^
21 |              v-for="(entry, index) in googleChatWebhookUrl"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
22 |              :key="index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
23 |              :prop="'googleChatWebhookUrl.' + index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
24 |              :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
25 |              class="el-form-item-list"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
26 |              label="">
   |  ^^^^^^^^^^^^^^^^^^^^^
27 |              <el-row :gutter="5" justify="space-between">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
28 |                <el-col :span="20">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
29 |                  <el-input
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
30 |                    v-model="googleChatWebhookUrl[index]"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
31 |                    :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
32 |                    placeholder="WebhookUrl"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
33 |                    @input="(val) => updategoogleChatWebhookUrl(val, index)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
34 |                </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
35 |                <el-col :span="4">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
36 |                  <el-button
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
37 |                    :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
38 |                    type="danger"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
39 |                    :icon="ElIconDelete"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
40 |                    circle
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
41 |                    plain
   |  ^^^^^^^^^^^^^^^^^^^^^^^
42 |                    @click="removegoogleChatWebhookUrlEntry(entry)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
43 |                </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
44 |              </el-row>
   |  ^^^^^^^^^^^^^^^^^^^^^
45 |            </el-form-item>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
46 |          </el-form>
   |  ^^^^^^^^^^^^^^^^^^
47 |  
   |  ^
48 |          <el-button :disabled="viewOnly" class="m-n-sm" @click="addgoogleChatWebhookUrlEntry">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
49 |            Add WebhookUrl
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
50 |          </el-button>
   |  ^^^^^^^^^^^^^^^^^^^^
51 |        </template>
   |  ^^^^^^^^^^^^^^^^^

 warning  in ./src/components/config/alert/ConfigAlertHttpPost.vue?vue&type=template&id=b8af485c

Module Warning (from ./node_modules/vue-loader/dist/templateLoader.js):
(deprecation COMPILER_NATIVE_TEMPLATE) <template> with no special directives will render as a native template element instead of its inner content in Vue 3.
10 |          </span>
11 |        </template>
12 |        <template>
   |        ^^^^^^^^^^
13 |          <!-- native modifier has been removed, please confirm whether the function has been affected  -->
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
14 |          <el-form
   |  ^^^^^^^^^^^^^^^^
15 |            ref="httpPostUrl"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^
16 |            :model="$store.state.config.alert"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
17 |            label-position="top"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
18 |            style="width: 360px"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
19 |            @submit.prevent>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
20 |            <el-form-item
   |  ^^^^^^^^^^^^^^^^^^^^^^^
21 |              v-for="(entry, index) in httpPostUrl"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
22 |              :key="index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
23 |              :prop="'httpPostUrl.' + index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
24 |              :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
25 |              class="el-form-item-list"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
26 |              label="">
   |  ^^^^^^^^^^^^^^^^^^^^^
27 |              <el-row :gutter="5" justify="space-between">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
28 |                <el-col :span="20">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
29 |                  <el-input
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
30 |                    v-model="httpPostUrl[index]"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
31 |                    :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
32 |                    placeholder="HttpPostUrls"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
33 |                    @input="(val) => updatehttpPostUrl(val, index)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
34 |                </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
35 |                <el-col :span="4">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
36 |                  <el-button
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
37 |                    :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
38 |                    type="danger"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
39 |                    :icon="ElIconDelete"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
40 |                    circle
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
41 |                    plain
   |  ^^^^^^^^^^^^^^^^^^^^^^^
42 |                    @click="removehttpPostUrlEntry(entry)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
43 |                </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
44 |              </el-row>
   |  ^^^^^^^^^^^^^^^^^^^^^
45 |            </el-form-item>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
46 |          </el-form>
   |  ^^^^^^^^^^^^^^^^^^
47 |  
   |  ^
48 |          <el-button :disabled="viewOnly" class="m-n-sm" @click="addhttpPostUrlEntry">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
49 |            Add HttpPostUrl
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
50 |          </el-button>
   |  ^^^^^^^^^^^^^^^^^^^^
51 |        </template>
   |  ^^^^^^^^^^^^^^^^^

 warning  in ./src/components/config/alert/ConfigAlertHttpPost2.vue?vue&type=template&id=5d0a7060

Module Warning (from ./node_modules/vue-loader/dist/templateLoader.js):
(deprecation COMPILER_NATIVE_TEMPLATE) <template> with no special directives will render as a native template element instead of its inner content in Vue 3.
10 |          </span>
11 |        </template>
12 |        <template>
   |        ^^^^^^^^^^
13 |          <!-- native modifier has been removed, please confirm whether the function has been affected  -->
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
14 |          <el-form
   |  ^^^^^^^^^^^^^^^^
15 |            ref="httpPost2Url"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
16 |            :model="$store.state.config.alert"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
17 |            label-position="top"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
18 |            style="width: 360px"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
19 |            @submit.prevent>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
20 |            <el-form-item
   |  ^^^^^^^^^^^^^^^^^^^^^^^
21 |              v-for="(entry, index) in httpPost2Url"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
22 |              :key="index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
23 |              :prop="'httpPost2Url.' + index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
24 |              :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
25 |              class="el-form-item-list"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
26 |              label="">
   |  ^^^^^^^^^^^^^^^^^^^^^
27 |              <el-row :gutter="5" justify="space-between">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
28 |                <el-col :span="20">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
29 |                  <el-input
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
30 |                    v-model="httpPost2Url[index]"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
31 |                    :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
32 |                    placeholder="HttpPost2Url"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
33 |                    @input="(val) => updatehttpPost2Url(val, index)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
34 |                </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
35 |                <el-col :span="4">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
36 |                  <el-button
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
37 |                    :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
38 |                    type="danger"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
39 |                    :icon="ElIconDelete"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
40 |                    circle
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
41 |                    plain
   |  ^^^^^^^^^^^^^^^^^^^^^^^
42 |                    @click="removehttpPost2UrlEntry(entry)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
43 |                </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
44 |              </el-row>
   |  ^^^^^^^^^^^^^^^^^^^^^
45 |            </el-form-item>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
46 |          </el-form>
   |  ^^^^^^^^^^^^^^^^^^
47 |  
   |  ^
48 |          <el-button :disabled="viewOnly" class="m-n-sm" @click="addhttpPost2UrlEntry">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
49 |            Add HttpPost2Url
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
50 |          </el-button>
   |  ^^^^^^^^^^^^^^^^^^^^
51 |        </template>
   |  ^^^^^^^^^^^^^^^^^

 warning  in ./src/components/config/alert/ConfigAlertMattermost.vue?vue&type=template&id=28be89ce

Module Warning (from ./node_modules/vue-loader/dist/templateLoader.js):
(deprecation COMPILER_NATIVE_TEMPLATE) <template> with no special directives will render as a native template element instead of its inner content in Vue 3.
10 |          </span>
11 |        </template>
12 |        <template>
   |        ^^^^^^^^^^
13 |          <!-- native modifier has been removed, please confirm whether the function has been affected  -->
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
14 |          <el-form
   |  ^^^^^^^^^^^^^^^^
15 |            ref="mattermostWebhookUrl"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
16 |            :model="$store.state.config.alert"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
17 |            label-position="top"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
18 |            style="width: 360px"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
19 |            @submit.prevent>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
20 |            <el-form-item
   |  ^^^^^^^^^^^^^^^^^^^^^^^
21 |              v-for="(entry, index) in mattermostWebhookUrl"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
22 |              :key="index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
23 |              :prop="'mattermostWebhookUrl.' + index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
24 |              :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
25 |              class="el-form-item-list"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
26 |              label="">
   |  ^^^^^^^^^^^^^^^^^^^^^
27 |              <el-row :gutter="5" justify="space-between">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
28 |                <el-col :span="20">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
29 |                  <el-input
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
30 |                    v-model="mattermostWebhookUrl[index]"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
31 |                    :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
32 |                    placeholder="WebhookUrl"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
33 |                    @input="(val) => updateMattermostWebhookUrl(val, index)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
34 |                </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
35 |                <el-col :span="4">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
36 |                  <el-button
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
37 |                    :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
38 |                    type="danger"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
39 |                    :icon="ElIconDelete"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
40 |                    circle
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
41 |                    plain
   |  ^^^^^^^^^^^^^^^^^^^^^^^
42 |                    @click="removeMattermostWebhookUrlEntry(entry)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
43 |                </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
44 |              </el-row>
   |  ^^^^^^^^^^^^^^^^^^^^^
45 |            </el-form-item>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
46 |          </el-form>
   |  ^^^^^^^^^^^^^^^^^^
47 |  
   |  ^
48 |          <el-button :disabled="viewOnly" class="m-n-sm" @click="addmattermostWebhookUrlEntry">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
49 |            Add WebhookUrl
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
50 |          </el-button>
   |  ^^^^^^^^^^^^^^^^^^^^
51 |        </template>
   |  ^^^^^^^^^^^^^^^^^

 warning  in ./src/components/config/alert/ConfigAlertMattermost.vue?vue&type=template&id=28be89ce

Module Warning (from ./node_modules/vue-loader/dist/templateLoader.js):
(deprecation COMPILER_NATIVE_TEMPLATE) <template> with no special directives will render as a native template element instead of its inner content in Vue 3.
61 |          </span>
62 |        </template>
63 |        <template>
   |        ^^^^^^^^^^
64 |          <!-- native modifier has been removed, please confirm whether the function has been affected  -->
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
65 |          <el-form
   |  ^^^^^^^^^^^^^^^^
66 |            ref="mattermostChannelOverride"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
67 |            :model="$store.state.config.alert"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
68 |            label-position="top"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
69 |            style="width: 360px"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
70 |            @submit.prevent>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
71 |            <el-form-item
   |  ^^^^^^^^^^^^^^^^^^^^^^^
72 |              v-for="(entry, index) in mattermostChannelOverride"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
73 |              :key="index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
74 |              :prop="'mattermostChannelOverride.' + index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
75 |              :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
76 |              class="el-form-item-list"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
77 |              label=""
   |  ^^^^^^^^^^^^^^^^^^^^
78 |              required>
   |  ^^^^^^^^^^^^^^^^^^^^^
79 |              <el-row :gutter="5" justify="space-between">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
80 |                <el-col :span="20">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
81 |                  <el-input
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
82 |                    v-model="mattermostChannelOverride[index]"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
83 |                    :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
84 |                    placeholder="MattermostChannelOverrides"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
85 |                    @input="(val) => updatemattermostChannelOverride(val, index)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
86 |                </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
87 |                <el-col :span="4">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
88 |                  <el-button
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
89 |                    :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
90 |                    type="danger"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
91 |                    :icon="ElIconDelete"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
92 |                    circle
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
93 |                    plain
   |  ^^^^^^^^^^^^^^^^^^^^^^^
94 |                    @click="removemattermostChannelOverrideEntry(entry)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
95 |                </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
96 |              </el-row>
   |  ^^^^^^^^^^^^^^^^^^^^^
97 |            </el-form-item>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
98 |          </el-form>
   |  ^^^^^^^^^^^^^^^^^^
99 |  
   |  ^
100|          <el-button :disabled="viewOnly" class="m-n-sm" @click="addmattermostChannelOverrideEntry">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
101|            Add ChannelOverrides
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
102|          </el-button>
   |  ^^^^^^^^^^^^^^^^^^^^
103|        </template>
   |  ^^^^^^^^^^^^^^^^^

 warning  in ./src/components/config/alert/ConfigAlertMsTeams.vue?vue&type=template&id=87e687d4

Module Warning (from ./node_modules/vue-loader/dist/templateLoader.js):
(deprecation COMPILER_NATIVE_TEMPLATE) <template> with no special directives will render as a native template element instead of its inner content in Vue 3.
10 |          </span>
11 |        </template>
12 |        <template>
   |        ^^^^^^^^^^
13 |          <!-- native modifier has been removed, please confirm whether the function has been affected  -->
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
14 |          <el-form
   |  ^^^^^^^^^^^^^^^^
15 |            ref="msTeamsWebhookUrl"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
16 |            :model="$store.state.config.alert"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
17 |            label-position="top"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
18 |            style="width: 360px"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
19 |            @submit.prevent>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
20 |            <el-form-item
   |  ^^^^^^^^^^^^^^^^^^^^^^^
21 |              v-for="(entry, index) in msTeamsWebhookUrl"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
22 |              :key="index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
23 |              :prop="'msTeamsWebhookUrl.' + index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
24 |              :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
25 |              class="el-form-item-list"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
26 |              label="">
   |  ^^^^^^^^^^^^^^^^^^^^^
27 |              <el-row :gutter="5" justify="space-between">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
28 |                <el-col :span="20">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
29 |                  <el-input
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
30 |                    v-model="msTeamsWebhookUrl[index]"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
31 |                    :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
32 |                    placeholder="WebhookUrl"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
33 |                    @input="(val) => updateMsTeamsWebhookUrl(val, index)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
34 |                </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
35 |                <el-col :span="4">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
36 |                  <el-button
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
37 |                    :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
38 |                    type="danger"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
39 |                    :icon="ElIconDelete"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
40 |                    circle
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
41 |                    plain
   |  ^^^^^^^^^^^^^^^^^^^^^^^
42 |                    @click="removeMsTeamsWebhookUrlEntry(entry)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
43 |                </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
44 |              </el-row>
   |  ^^^^^^^^^^^^^^^^^^^^^
45 |            </el-form-item>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
46 |          </el-form>
   |  ^^^^^^^^^^^^^^^^^^
47 |  
   |  ^
48 |          <el-button :disabled="viewOnly" class="m-n-sm" @click="addMsTeamsWebhookUrlEntry">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
49 |            Add WebhookUrl
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
50 |          </el-button>
   |  ^^^^^^^^^^^^^^^^^^^^
51 |        </template>
   |  ^^^^^^^^^^^^^^^^^

 warning  in ./src/components/config/alert/ConfigAlertPagerDuty.vue?vue&type=template&id=5097f59f

Module Warning (from ./node_modules/vue-loader/dist/templateLoader.js):
(deprecation COMPILER_NATIVE_TEMPLATE) <template> with no special directives will render as a native template element instead of its inner content in Vue 3.
54 |          </span>
55 |        </template>
56 |        <template>
   |        ^^^^^^^^^^
57 |          <!-- native modifier has been removed, please confirm whether the function has been affected  -->
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
58 |          <el-form
   |  ^^^^^^^^^^^^^^^^
59 |            ref="pagerdutyIncidentKeyArgs"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
60 |            :model="$store.state.config.alert"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
61 |            label-position="top"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
62 |            style="width: 360px"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
63 |            @submit.prevent>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
64 |            <el-form-item
   |  ^^^^^^^^^^^^^^^^^^^^^^^
65 |              v-for="(entry, index) in pagerdutyIncidentKeyArgs"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
66 |              :key="index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
67 |              :prop="'pagerdutyIncidentKeyArgs.' + index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
68 |              :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
69 |              class="el-form-item-list"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
70 |              label=""
   |  ^^^^^^^^^^^^^^^^^^^^
71 |              required>
   |  ^^^^^^^^^^^^^^^^^^^^^
72 |              <el-row :gutter="5" justify="space-between">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
73 |                <el-col :span="20">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
74 |                  <el-input
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
75 |                    v-model="pagerdutyIncidentKeyArgs[index]"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
76 |                    :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
77 |                    placeholder="Incident Key Args"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
78 |                    @input="(val) => updatePagerdutyIncidentKeyArgs(val, index)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
79 |                </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
80 |                <el-col :span="4">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
81 |                  <el-button
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
82 |                    :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
83 |                    type="danger"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
84 |                    :icon="ElIconDelete"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
85 |                    circle
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
86 |                    plain
   |  ^^^^^^^^^^^^^^^^^^^^^^^
87 |                    @click="removePagerdutyIncidentKeyArgsEntry(entry)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
88 |                </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
89 |              </el-row>
   |  ^^^^^^^^^^^^^^^^^^^^^
90 |            </el-form-item>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
91 |          </el-form>
   |  ^^^^^^^^^^^^^^^^^^
92 |  
   |  ^
93 |          <el-button :disabled="viewOnly" class="m-n-sm" @click="addPagerdutyIncidentKeyArgsEntry">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
94 |            Add Incident Key Args
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
95 |          </el-button>
   |  ^^^^^^^^^^^^^^^^^^^^
96 |        </template>
   |  ^^^^^^^^^^^^^^^^^

 warning  in ./src/components/config/alert/ConfigAlertPagerDuty.vue?vue&type=template&id=5097f59f

Module Warning (from ./node_modules/vue-loader/dist/templateLoader.js):
(deprecation COMPILER_NATIVE_TEMPLATE) <template> with no special directives will render as a native template element instead of its inner content in Vue 3.
122|            </span>
123|          </template>
124|          <template>
   |          ^^^^^^^^^^
125|            <!-- native modifier has been removed, please confirm whether the function has been affected  -->
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
126|            <el-form
   |  ^^^^^^^^^^^^^^^^^^
127|              ref="pagerdutyV2PayloadClassArgs"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
128|              :model="$store.state.config.alert"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
129|              label-position="top"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
130|              style="width: 360px"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
131|              @submit.prevent>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
132|              <el-form-item
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
133|                v-for="(entry, index) in pagerdutyV2PayloadClassArgs"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
134|                :key="index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
135|                :prop="'pagerdutyV2PayloadClassArgs.' + index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
136|                :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
137|                class="el-form-item-list"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
138|                label=""
   |  ^^^^^^^^^^^^^^^^^^^^^^
139|                required>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
140|                <el-row :gutter="5" justify="space-between">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
141|                  <el-col :span="20">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
142|                    <el-input
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^
143|                      v-model="pagerdutyV2PayloadClassArgs[index]"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
144|                      :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
145|                      placeholder="Payload Class Args"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
146|                      @input="(val) => updatePagerdutyV2PayloadClassArgs(val, index)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
147|                  </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
148|                  <el-col :span="4">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
149|                    <el-button
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
150|                      :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
151|                      type="danger"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
152|                      :icon="ElIconDelete"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
153|                      circle
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
154|                      plain
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
155|                      @click="removePagerdutyV2PayloadClassArgsEntry(entry)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
156|                  </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
157|                </el-row>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
158|              </el-form-item>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^
159|            </el-form>
   |  ^^^^^^^^^^^^^^^^^^^^
160|  
   |  ^
161|            <el-button :disabled="viewOnly" class="m-n-sm" @click="addPagerdutyV2PayloadClassArgsEntry">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
162|              Add Payload Class Args
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
163|            </el-button>
   |  ^^^^^^^^^^^^^^^^^^^^^^
164|          </template>
   |  ^^^^^^^^^^^^^^^^^^^

 warning  in ./src/components/config/alert/ConfigAlertPagerDuty.vue?vue&type=template&id=5097f59f

Module Warning (from ./node_modules/vue-loader/dist/templateLoader.js):
(deprecation COMPILER_NATIVE_TEMPLATE) <template> with no special directives will render as a native template element instead of its inner content in Vue 3.
181|            </span>
182|          </template>
183|          <template>
   |          ^^^^^^^^^^
184|            <!-- native modifier has been removed, please confirm whether the function has been affected  -->
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
185|            <el-form
   |  ^^^^^^^^^^^^^^^^^^
186|              ref="pagerdutyV2PayloadComponentArgs"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
187|              :model="$store.state.config.alert"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
188|              label-position="top"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
189|              style="width: 360px"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
190|              @submit.prevent>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
191|              <el-form-item
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
192|                v-for="(entry, index) in pagerdutyV2PayloadComponentArgs"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
193|                :key="index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
194|                :prop="'pagerdutyV2PayloadComponentArgs.' + index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
195|                :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
196|                class="el-form-item-list"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
197|                label=""
   |  ^^^^^^^^^^^^^^^^^^^^^^
198|                required>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
199|                <el-row :gutter="5" justify="space-between">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
200|                  <el-col :span="20">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
201|                    <el-input
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^
202|                      v-model="pagerdutyV2PayloadComponentArgs[index]"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
203|                      :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
204|                      placeholder="Payload Component Args"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
205|                      @input="(val) => updatePagerdutyV2PayloadComponentArgs(val, index)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
206|                  </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
207|                  <el-col :span="4">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
208|                    <el-button
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
209|                      :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
210|                      type="danger"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
211|                      :icon="ElIconDelete"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
212|                      circle
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
213|                      plain
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
214|                      @click="removePagerdutyV2PayloadComponentArgsEntry(entry)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
215|                  </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
216|                </el-row>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
217|              </el-form-item>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^
218|            </el-form>
   |  ^^^^^^^^^^^^^^^^^^^^
219|  
   |  ^
220|            <el-button :disabled="viewOnly" class="m-n-sm" @click="addPagerdutyV2PayloadComponentArgsEntry">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
221|              Add Payload Component Args
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
222|            </el-button>
   |  ^^^^^^^^^^^^^^^^^^^^^^
223|          </template>
   |  ^^^^^^^^^^^^^^^^^^^

 warning  in ./src/components/config/alert/ConfigAlertPagerDuty.vue?vue&type=template&id=5097f59f

Module Warning (from ./node_modules/vue-loader/dist/templateLoader.js):
(deprecation COMPILER_NATIVE_TEMPLATE) <template> with no special directives will render as a native template element instead of its inner content in Vue 3.
240|            </span>
241|          </template>
242|          <template>
   |          ^^^^^^^^^^
243|            <!-- native modifier has been removed, please confirm whether the function has been affected  -->
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
244|            <el-form
   |  ^^^^^^^^^^^^^^^^^^
245|              ref="pagerdutyV2PayloadGroupArgs"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
246|              :model="$store.state.config.alert"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
247|              label-position="top"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
248|              style="width: 360px"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
249|              @submit.prevent>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
250|              <el-form-item
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
251|                v-for="(entry, index) in pagerdutyV2PayloadGroupArgs"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
252|                :key="index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
253|                :prop="'pagerdutyV2PayloadGroupArgs.' + index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
254|                :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
255|                class="el-form-item-list"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
256|                label=""
   |  ^^^^^^^^^^^^^^^^^^^^^^
257|                required>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
258|                <el-row :gutter="5" justify="space-between">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
259|                  <el-col :span="20">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
260|                    <el-input
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^
261|                      v-model="pagerdutyV2PayloadGroupArgs[index]"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
262|                      :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
263|                      placeholder="Payload Group Args"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
264|                      @input="(val) => updatePagerdutyV2PayloadGroupArgs(val, index)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
265|                  </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
266|                  <el-col :span="4">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
267|                    <el-button
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
268|                      :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
269|                      type="danger"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
270|                      :icon="ElIconDelete"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
271|                      circle
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
272|                      plain
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
273|                      @click="removePagerdutyV2PayloadGroupArgsEntry(entry)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
274|                  </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
275|                </el-row>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
276|              </el-form-item>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^
277|            </el-form>
   |  ^^^^^^^^^^^^^^^^^^^^
278|  
   |  ^
279|            <el-button :disabled="viewOnly" class="m-n-sm" @click="addPagerdutyV2PayloadGroupArgsEntry">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
280|              Add Payload Group Args
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
281|            </el-button>
   |  ^^^^^^^^^^^^^^^^^^^^^^
282|          </template>
   |  ^^^^^^^^^^^^^^^^^^^

 warning  in ./src/components/config/alert/ConfigAlertPagerDuty.vue?vue&type=template&id=5097f59f

Module Warning (from ./node_modules/vue-loader/dist/templateLoader.js):
(deprecation COMPILER_NATIVE_TEMPLATE) <template> with no special directives will render as a native template element instead of its inner content in Vue 3.
319|            </span>
320|          </template>
321|          <template>
   |          ^^^^^^^^^^
322|            <!-- native modifier has been removed, please confirm whether the function has been affected  -->
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
323|            <el-form
   |  ^^^^^^^^^^^^^^^^^^
324|              ref="pagerdutyV2PayloadSourceArgs"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
325|              :model="$store.state.config.alert"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
326|              label-position="top"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
327|              style="width: 360px"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
328|              @submit.prevent>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
329|              <el-form-item
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
330|                v-for="(entry, index) in pagerdutyV2PayloadSourceArgs"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
331|                :key="index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
332|                :prop="'pagerdutyV2PayloadSourceArgs.' + index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
333|                :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
334|                class="el-form-item-list"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
335|                label=""
   |  ^^^^^^^^^^^^^^^^^^^^^^
336|                required>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
337|                <el-row :gutter="5" justify="space-between">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
338|                  <el-col :span="20">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
339|                    <el-input
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^
340|                      v-model="pagerdutyV2PayloadSourceArgs[index]"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
341|                      :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
342|                      placeholder="Payload Source Args"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
343|                      @input="(val) => updatePagerdutyV2PayloadSourceArgs(val, index)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
344|                  </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
345|                  <el-col :span="4">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
346|                    <el-button
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
347|                      :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
348|                      type="danger"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
349|                      :icon="ElIconDelete"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
350|                      circle
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
351|                      plain
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
352|                      @click="removePagerdutyV2PayloadSourceArgsEntry(entry)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
353|                  </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
354|                </el-row>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
355|              </el-form-item>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^
356|            </el-form>
   |  ^^^^^^^^^^^^^^^^^^^^
357|  
   |  ^
358|            <el-button :disabled="viewOnly" class="m-n-sm" @click="addPagerdutyV2PayloadSourceArgsEntry">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
359|              Add Payload Source Args
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
360|            </el-button>
   |  ^^^^^^^^^^^^^^^^^^^^^^
361|          </template>
   |  ^^^^^^^^^^^^^^^^^^^

 warning  in ./src/components/config/alert/ConfigAlertRocketChat.vue?vue&type=template&id=6afc3856

Module Warning (from ./node_modules/vue-loader/dist/templateLoader.js):
(deprecation COMPILER_NATIVE_TEMPLATE) <template> with no special directives will render as a native template element instead of its inner content in Vue 3.
10 |          </span>
11 |        </template>
12 |        <template>
   |        ^^^^^^^^^^
13 |          <!-- native modifier has been removed, please confirm whether the function has been affected  -->
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
14 |          <el-form
   |  ^^^^^^^^^^^^^^^^
15 |            ref="rocketChatWebhookUrl"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
16 |            :model="$store.state.config.alert"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
17 |            label-position="top"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
18 |            style="width: 360px"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
19 |            @submit.prevent>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
20 |            <el-form-item
   |  ^^^^^^^^^^^^^^^^^^^^^^^
21 |              v-for="(entry, index) in rocketChatWebhookUrl"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
22 |              :key="index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
23 |              :prop="'rocketChatWebhookUrl.' + index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
24 |              :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
25 |              class="el-form-item-list"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
26 |              label="">
   |  ^^^^^^^^^^^^^^^^^^^^^
27 |              <el-row :gutter="5" justify="space-between">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
28 |                <el-col :span="20">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
29 |                  <el-input
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
30 |                    v-model="rocketChatWebhookUrl[index]"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
31 |                    :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
32 |                    placeholder="WebhookUrl"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
33 |                    @input="(val) => updateRocketChatWebhookUrl(val, index)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
34 |                </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
35 |                <el-col :span="4">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
36 |                  <el-button
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
37 |                    :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
38 |                    type="danger"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
39 |                    :icon="ElIconDelete"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
40 |                    circle
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
41 |                    plain
   |  ^^^^^^^^^^^^^^^^^^^^^^^
42 |                    @click="removeRocketChatWebhookUrlEntry(entry)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
43 |                </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
44 |              </el-row>
   |  ^^^^^^^^^^^^^^^^^^^^^
45 |            </el-form-item>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
46 |          </el-form>
   |  ^^^^^^^^^^^^^^^^^^
47 |  
   |  ^
48 |          <el-button :disabled="viewOnly" class="m-n-sm" @click="addRocketChatWebhookUrlEntry">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
49 |            Add WebhookUrl
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
50 |          </el-button>
   |  ^^^^^^^^^^^^^^^^^^^^
51 |        </template>
   |  ^^^^^^^^^^^^^^^^^

 warning  in ./src/components/config/alert/ConfigAlertRocketChat.vue?vue&type=template&id=6afc3856

Module Warning (from ./node_modules/vue-loader/dist/templateLoader.js):
(deprecation COMPILER_NATIVE_TEMPLATE) <template> with no special directives will render as a native template element instead of its inner content in Vue 3.
61 |          </span>
62 |        </template>
63 |        <template>
   |        ^^^^^^^^^^
64 |          <!-- native modifier has been removed, please confirm whether the function has been affected  -->
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
65 |          <el-form
   |  ^^^^^^^^^^^^^^^^
66 |            ref="rocketChatChannelOverride"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
67 |            :model="$store.state.config.alert"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
68 |            label-position="top"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
69 |            style="width: 360px"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
70 |            @submit.prevent>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
71 |            <el-form-item
   |  ^^^^^^^^^^^^^^^^^^^^^^^
72 |              v-for="(entry, index) in rocketChatChannelOverride"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
73 |              :key="index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
74 |              :prop="'rocketChatChannelOverride.' + index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
75 |              :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
76 |              class="el-form-item-list"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
77 |              label=""
   |  ^^^^^^^^^^^^^^^^^^^^
78 |              required>
   |  ^^^^^^^^^^^^^^^^^^^^^
79 |              <el-row :gutter="5" justify="space-between">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
80 |                <el-col :span="20">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
81 |                  <el-input
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
82 |                    v-model="rocketChatChannelOverride[index]"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
83 |                    :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
84 |                    placeholder="RocketChatChannelOverrides"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
85 |                    @input="(val) => updateRocketChatChannelOverride(val, index)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
86 |                </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
87 |                <el-col :span="4">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
88 |                  <el-button
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
89 |                    :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
90 |                    type="danger"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
91 |                    :icon="ElIconDelete"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
92 |                    circle
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
93 |                    plain
   |  ^^^^^^^^^^^^^^^^^^^^^^^
94 |                    @click="removeRocketChatChannelOverrideEntry(entry)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
95 |                </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
96 |              </el-row>
   |  ^^^^^^^^^^^^^^^^^^^^^
97 |            </el-form-item>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
98 |          </el-form>
   |  ^^^^^^^^^^^^^^^^^^
99 |  
   |  ^
100|          <el-button :disabled="viewOnly" class="m-n-sm" @click="addRocketChatChannelOverrideEntry">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
101|            Add ChatChannelOverride
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
102|          </el-button>
   |  ^^^^^^^^^^^^^^^^^^^^
103|        </template>
   |  ^^^^^^^^^^^^^^^^^

 warning  in ./src/components/config/alert/ConfigAlertSlack.vue?vue&type=template&id=03706376

Module Warning (from ./node_modules/vue-loader/dist/templateLoader.js):
(deprecation COMPILER_NATIVE_TEMPLATE) <template> with no special directives will render as a native template element instead of its inner content in Vue 3.
10 |          </span>
11 |        </template>
12 |        <template>
   |        ^^^^^^^^^^
13 |          <!-- native modifier has been removed, please confirm whether the function has been affected  -->
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
14 |          <el-form
   |  ^^^^^^^^^^^^^^^^
15 |            ref="slackWebhookUrl"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
16 |            :model="$store.state.config.alert"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
17 |            label-position="top"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
18 |            style="width: 360px"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
19 |            @submit.prevent>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
20 |            <el-form-item
   |  ^^^^^^^^^^^^^^^^^^^^^^^
21 |              v-for="(entry, index) in slackWebhookUrl"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
22 |              :key="index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
23 |              :prop="'slackWebhookUrl.' + index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
24 |              :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
25 |              class="el-form-item-list"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
26 |              label="">
   |  ^^^^^^^^^^^^^^^^^^^^^
27 |              <el-row :gutter="5" justify="space-between">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
28 |                <el-col :span="20">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
29 |                  <el-input
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
30 |                    v-model="slackWebhookUrl[index]"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
31 |                    :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
32 |                    placeholder="WebhookUrl"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
33 |                    @input="(val) => updateslackWebhookUrl(val, index)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
34 |                </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
35 |                <el-col :span="4">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
36 |                  <el-button
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
37 |                    :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
38 |                    type="danger"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
39 |                    :icon="ElIconDelete"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
40 |                    circle
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
41 |                    plain
   |  ^^^^^^^^^^^^^^^^^^^^^^^
42 |                    @click="removeslackWebhookUrlEntry(entry)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
43 |                </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
44 |              </el-row>
   |  ^^^^^^^^^^^^^^^^^^^^^
45 |            </el-form-item>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
46 |          </el-form>
   |  ^^^^^^^^^^^^^^^^^^
47 |  
   |  ^
48 |          <el-button :disabled="viewOnly" class="m-n-sm" @click="addslackWebhookUrlEntry">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
49 |            Add WebhookUrl
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
50 |          </el-button>
   |  ^^^^^^^^^^^^^^^^^^^^
51 |        </template>
   |  ^^^^^^^^^^^^^^^^^

 warning  in ./src/components/config/alert/ConfigAlertSlack.vue?vue&type=template&id=03706376

Module Warning (from ./node_modules/vue-loader/dist/templateLoader.js):
(deprecation COMPILER_NATIVE_TEMPLATE) <template> with no special directives will render as a native template element instead of its inner content in Vue 3.
61 |          </span>
62 |        </template>
63 |        <template>
   |        ^^^^^^^^^^
64 |          <!-- native modifier has been removed, please confirm whether the function has been affected  -->
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
65 |          <el-form
   |  ^^^^^^^^^^^^^^^^
66 |            ref="slackChannelOverride"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
67 |            :model="$store.state.config.alert"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
68 |            label-position="top"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
69 |            style="width: 360px"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
70 |            @submit.prevent>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
71 |            <el-form-item
   |  ^^^^^^^^^^^^^^^^^^^^^^^
72 |              v-for="(entry, index) in slackChannelOverride"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
73 |              :key="index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
74 |              :prop="'slackChannelOverride.' + index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
75 |              :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
76 |              class="el-form-item-list"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
77 |              label=""
   |  ^^^^^^^^^^^^^^^^^^^^
78 |              required>
   |  ^^^^^^^^^^^^^^^^^^^^^
79 |              <el-row :gutter="5" justify="space-between">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
80 |                <el-col :span="20">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
81 |                  <el-input
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
82 |                    v-model="slackChannelOverride[index]"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
83 |                    :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
84 |                    placeholder="SlackChannelOverrides"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
85 |                    @input="(val) => updateslackChannelOverride(val, index)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
86 |                </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
87 |                <el-col :span="4">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
88 |                  <el-button
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
89 |                    :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
90 |                    type="danger"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
91 |                    :icon="ElIconDelete"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
92 |                    circle
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
93 |                    plain
   |  ^^^^^^^^^^^^^^^^^^^^^^^
94 |                    @click="removeslackChannelOverrideEntry(entry)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
95 |                </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
96 |              </el-row>
   |  ^^^^^^^^^^^^^^^^^^^^^
97 |            </el-form-item>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
98 |          </el-form>
   |  ^^^^^^^^^^^^^^^^^^
99 |  
   |  ^
100|          <el-button :disabled="viewOnly" class="m-n-sm" @click="addslackChannelOverrideEntry">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
101|            Add ChannelOverride
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
102|          </el-button>
   |  ^^^^^^^^^^^^^^^^^^^^
103|        </template>
   |  ^^^^^^^^^^^^^^^^^

 warning  in ./src/components/config/alert/ConfigAlertSubjectBody.vue?vue&type=template&id=2d7a3f54&scoped=true

Module Warning (from ./node_modules/vue-loader/dist/templateLoader.js):
(deprecation COMPILER_NATIVE_TEMPLATE) <template> with no special directives will render as a native template element instead of its inner content in Vue 3.
39 |              </span>
40 |            </template>
41 |            <template>
   |            ^^^^^^^^^^
42 |              <!-- native modifier has been removed, please confirm whether the function has been affected  -->
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
43 |              <el-form
   |  ^^^^^^^^^^^^^^^^^^^^
44 |                ref="alertSubjectArgs"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
45 |                :model="$store.state.config.alert"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
46 |                label-position="top"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
47 |                style="width: 360px"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
48 |                @submit.prevent>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
49 |                <el-form-item
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^
50 |                  v-for="(entry, index) in alertSubjectArgs"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
51 |                  :key="index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
52 |                  :prop="'alertSubjectArgs.' + index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
53 |                  :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
54 |                  class="el-form-item-list"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
55 |                  label=""
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
56 |                  required>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
57 |                  <el-row :gutter="5" justify="space-between">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
58 |                    <el-col :span="20">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
59 |                      <el-input
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
60 |                        v-model="alertSubjectArgs[index]"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
61 |                        :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
62 |                        placeholder=""
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
63 |                        @input="(val) => updateAlertSubjectArgs(val, index)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
64 |                    </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^
65 |                    <el-col :span="4">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
66 |                      <el-button
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
67 |                        :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
68 |                        type="danger"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
69 |                        :icon="ElIconDelete"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
70 |                        circle
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
71 |                        plain
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^
72 |                        @click="removeAlertSubjectArgsEntry(entry)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
73 |                    </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^
74 |                  </el-row>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
75 |                </el-form-item>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
76 |              </el-form>
   |  ^^^^^^^^^^^^^^^^^^^^^^
77 |  
   |  ^
78 |              <el-button :disabled="viewOnly" class="m-n-sm" @click="addAlertSubjectArgsEntry">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
79 |                Add alert_subject_args
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
80 |              </el-button>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
81 |            </template>
   |  ^^^^^^^^^^^^^^^^^^^^^

 warning  in ./src/components/config/alert/ConfigAlertSubjectBody.vue?vue&type=template&id=2d7a3f54&scoped=true

Module Warning (from ./node_modules/vue-loader/dist/templateLoader.js):
(deprecation COMPILER_NATIVE_TEMPLATE) <template> with no special directives will render as a native template element instead of its inner content in Vue 3.
116|              </span>
117|            </template>
118|            <template>
   |            ^^^^^^^^^^
119|              <!-- native modifier has been removed, please confirm whether the function has been affected  -->
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
120|              <el-form
   |  ^^^^^^^^^^^^^^^^^^^^
121|                ref="alertTextArgs"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
122|                :model="$store.state.config.alert"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
123|                label-position="top"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
124|                style="width: 360px"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
125|                @submit.prevent>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
126|                <el-form-item
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^
127|                  v-for="(entry, index) in alertTextArgs"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
128|                  :key="index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
129|                  :prop="'alertTextArgs.' + index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
130|                  :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
131|                  class="el-form-item-list"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
132|                  label=""
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
133|                  required>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
134|                  <el-row :gutter="5" justify="space-between">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
135|                    <el-col :span="20">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
136|                      <el-input
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
137|                        v-model="alertTextArgs[index]"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
138|                        :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
139|                        placeholder=""
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
140|                        @input="(val) => updateAlertTextArgs(val, index)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
141|                    </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^
142|                    <el-col :span="4">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
143|                      <el-button
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
144|                        :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
145|                        type="danger"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
146|                        :icon="ElIconDelete"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
147|                        circle
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
148|                        plain
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^
149|                        @click="removeAlertTextArgsEntry(entry)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
150|                    </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^
151|                  </el-row>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
152|                </el-form-item>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
153|              </el-form>
   |  ^^^^^^^^^^^^^^^^^^^^^^
154|  
   |  ^
155|              <el-button :disabled="viewOnly" class="m-n-sm" @click="addAlertTextArgsEntry">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
156|                Add alert_text_args
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
157|              </el-button>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
158|            </template>
   |  ^^^^^^^^^^^^^^^^^^^^^

 warning  in ./src/components/config/alert/ConfigAlertTencentSms.vue?vue&type=template&id=9dc38044

Module Warning (from ./node_modules/vue-loader/dist/templateLoader.js):
(deprecation COMPILER_NATIVE_TEMPLATE) <template> with no special directives will render as a native template element instead of its inner content in Vue 3.
28 |          </span>
29 |        </template>
30 |        <template>
   |        ^^^^^^^^^^
31 |          <!-- native modifier has been removed, please confirm whether the function has been affected  -->
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
32 |          <el-form
   |  ^^^^^^^^^^^^^^^^
33 |            ref="tencentSmsToNumber"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
34 |            :model="$store.state.config.alert"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
35 |            label-position="top"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
36 |            style="width: 360px"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
37 |            required
   |  ^^^^^^^^^^^^^^^^^^
38 |            @submit.prevent>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
39 |            <el-form-item
   |  ^^^^^^^^^^^^^^^^^^^^^^^
40 |              v-for="(entry, index) in tencentSmsToNumber"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
41 |              :key="index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
42 |              :prop="'tencentSmsToNumber.' + index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
43 |              :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
44 |              class="el-form-item-list"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
45 |              label=""
   |  ^^^^^^^^^^^^^^^^^^^^
46 |              required>
   |  ^^^^^^^^^^^^^^^^^^^^^
47 |              <el-row :gutter="5" justify="space-between">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
48 |                <el-col :span="20">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
49 |                  <el-input
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
50 |                    v-model="tencentSmsToNumber[index]"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
51 |                    :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
52 |                    placeholder="TencentSmsToNumber"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
53 |                    @input="(val) => updateTencentSmsToNumber(val, index)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
54 |                </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
55 |                <el-col :span="4">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
56 |                  <el-button
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
57 |                    :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
58 |                    type="danger"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
59 |                    :icon="ElIconDelete"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
60 |                    circle
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
61 |                    plain
   |  ^^^^^^^^^^^^^^^^^^^^^^^
62 |                    @click="removeTencentSmsToNumberEntry(entry)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
63 |                </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
64 |              </el-row>
   |  ^^^^^^^^^^^^^^^^^^^^^
65 |            </el-form-item>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
66 |          </el-form>
   |  ^^^^^^^^^^^^^^^^^^
67 |  
   |  ^
68 |          <el-button :disabled="viewOnly" class="m-n-sm" @click="addTencentSmsToNumberEntry">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
69 |            Add target mobile number
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
70 |          </el-button>
   |  ^^^^^^^^^^^^^^^^^^^^
71 |        </template>
   |  ^^^^^^^^^^^^^^^^^

 warning  in ./src/components/config/alert/ConfigAlertTencentSms.vue?vue&type=template&id=9dc38044

Module Warning (from ./node_modules/vue-loader/dist/templateLoader.js):
(deprecation COMPILER_NATIVE_TEMPLATE) <template> with no special directives will render as a native template element instead of its inner content in Vue 3.
104|          </span>
105|        </template>
106|        <template>
   |        ^^^^^^^^^^
107|          <!-- native modifier has been removed, please confirm whether the function has been affected  -->
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
108|          <el-form
   |  ^^^^^^^^^^^^^^^^
109|            ref="tencentSmsTemplateParm"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
110|            :model="$store.state.config.alert"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
111|            label-position="top"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
112|            style="width: 360px"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
113|            @submit.prevent>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
114|            <el-form-item
   |  ^^^^^^^^^^^^^^^^^^^^^^^
115|              v-for="(entry, index) in tencentSmsTemplateParm"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
116|              :key="index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
117|              :prop="'tencentSmsTemplateParm.' + index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
118|              :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
119|              class="el-form-item-list"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
120|              label=""
   |  ^^^^^^^^^^^^^^^^^^^^
121|              required>
   |  ^^^^^^^^^^^^^^^^^^^^^
122|              <el-row :gutter="5" justify="space-between">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
123|                <el-col :span="20">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
124|                  <el-input
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
125|                    v-model="tencentSmsTemplateParm[index]"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
126|                    :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
127|                    placeholder="TencentSmsTemplateParm"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
128|                    @input="(val) => updateTencentSmsTemplateParm(val, index)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
129|                </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
130|                <el-col :span="4">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
131|                  <el-button
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
132|                    :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
133|                    type="danger"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
134|                    :icon="ElIconDelete"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
135|                    circle
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
136|                    plain
   |  ^^^^^^^^^^^^^^^^^^^^^^^
137|                    @click="removeTencentSmsTemplateParmEntry(entry)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
138|                </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
139|              </el-row>
   |  ^^^^^^^^^^^^^^^^^^^^^
140|            </el-form-item>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
141|          </el-form>
   |  ^^^^^^^^^^^^^^^^^^
142|  
   |  ^
143|          <el-button :disabled="viewOnly" class="m-n-sm" @click="addTencentSmsTemplateParmEntry">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
144|            Add template parm
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^
145|          </el-button>
   |  ^^^^^^^^^^^^^^^^^^^^
146|        </template>
   |  ^^^^^^^^^^^^^^^^^

 warning  in ./src/components/config/alert/ConfigAlertTheHive.vue?vue&type=template&id=18f73b67

Module Warning (from ./node_modules/vue-loader/dist/templateLoader.js):
(deprecation COMPILER_NATIVE_TEMPLATE) <template> with no special directives will render as a native template element instead of its inner content in Vue 3.
35 |          </span>
36 |        </template>
37 |        <template>
   |        ^^^^^^^^^^
38 |          <!-- native modifier has been removed, please confirm whether the function has been affected  -->
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
39 |          <el-form
   |  ^^^^^^^^^^^^^^^^
40 |            ref="hiveAlertConfigTags"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
41 |            :model="$store.state.config.alert"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
42 |            label-position="top"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
43 |            style="width: 360px"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
44 |            @submit.prevent>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
45 |            <el-form-item
   |  ^^^^^^^^^^^^^^^^^^^^^^^
46 |              v-for="(entry, index) in hiveAlertConfigTags"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
47 |              :key="index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
48 |              :prop="'hiveAlertConfigTags.' + index"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
49 |              :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
50 |              class="el-form-item-list"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
51 |              label=""
   |  ^^^^^^^^^^^^^^^^^^^^
52 |              required>
   |  ^^^^^^^^^^^^^^^^^^^^^
53 |              <el-row :gutter="5" justify="space-between">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
54 |                <el-col :span="20">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
55 |                  <el-input
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
56 |                    v-model="hiveAlertConfigTags[index]"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
57 |                    :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
58 |                    placeholder="HiveAlertConfigTags"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
59 |                    @input="(val) => updateHiveAlertConfigTags(val, index)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
60 |                </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
61 |                <el-col :span="4">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
62 |                  <el-button
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^
63 |                    :disabled="viewOnly"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
64 |                    type="danger"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
65 |                    :icon="ElIconDelete"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
66 |                    circle
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
67 |                    plain
   |  ^^^^^^^^^^^^^^^^^^^^^^^
68 |                    @click="removeHiveAlertConfigTagsEntry(entry)" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
69 |                </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
70 |              </el-row>
   |  ^^^^^^^^^^^^^^^^^^^^^
71 |            </el-form-item>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^
72 |          </el-form>
   |  ^^^^^^^^^^^^^^^^^^
73 |  
   |  ^
74 |          <el-button :disabled="viewOnly" class="m-n-sm" @click="addHiveAlertConfigTagsEntry">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
75 |            Add HiveAlertConfigTags
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
76 |          </el-button>
   |  ^^^^^^^^^^^^^^^^^^^^
77 |        </template>
   |  ^^^^^^^^^^^^^^^^^

 warning  in ./src/views/RuleView.vue?vue&type=template&id=f29d9d0a

Module Warning (from ./node_modules/vue-loader/dist/templateLoader.js):
(deprecation COMPILER_NATIVE_TEMPLATE) <template> with no special directives will render as a native template element instead of its inner content in Vue 3.
90 |              </span>
91 |            </template>
92 |            <template>
   |            ^^^^^^^^^^
93 |              <el-row justify="space-around">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
94 |                <el-col :span="24" align="center">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
95 |                  <el-button @click="handleSilence('minutes', 5)">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
96 |                    5 minutes
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^
97 |                  </el-button>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
98 |                  <el-button @click="handleSilence('hour', 1)">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
99 |                    1 hour
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
100|                  </el-button>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
101|                  <el-button @click="handleSilence('day', 1)">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
102|                    1 day
   |  ^^^^^^^^^^^^^^^^^^^^^^^
103|                  </el-button>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
104|                </el-col>
   |  ^^^^^^^^^^^^^^^^^^^^^^^
105|              </el-row>
   |  ^^^^^^^^^^^^^^^^^^^^^
106|              <hr>
   |  ^^^^^^^^^^^^^^^^
107|              <ElastalertTimePicker
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
108|                v-if="silenceTime"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
109|                :unit="Object.keys(silenceTime)[0]"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
110|                :amount="Object.values(silenceTime)[0]"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
111|                @input="updateSilenceTime" />
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
112|              <el-button
   |  ^^^^^^^^^^^^^^^^^^^^^^
113|                class="m-w-sm"
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
114|                @click="handleSilence(Object.keys(silenceTime)[0], Object.values(silenceTime)[0])">
   |  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
115|                Silence
   |  ^^^^^^^^^^^^^^^^^^^^^
116|              </el-button>
   |  ^^^^^^^^^^^^^^^^^^^^^^^^
117|            </template>
   |  ^^^^^^^^^^^^^^^^^^^^^


  App running at:
  - Local:   http://localhost:8080/ 
  - Network: http://172.16.0.76:8080/

  Note that the development build is not optimized.
  To create a production build, run npm run build.


```


```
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