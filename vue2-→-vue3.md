**npm package**

* [vue](https://www.npmjs.com/package/vue)<br>
Change 3.x<br>
https://v3-migration.vuejs.org/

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
||||
||||
||||
||||
* [vue-router](https://www.npmjs.com/package/vue-router)<br>
Change 4.x<br>
**router.js**

```
- import Router from 'vue-router';
+ import { createRouter, createWebHistory } from "vue-router";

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
Change 4.x<br>
**store/index.js**

```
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

```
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
- <i v-if="silencePopoverVisible" class="el-icon-caret-top el-icon-right" />
+ <el-icon v-if="!silencePopoverVisible" class="el-icon-right">
+   <el-icon-caret-bottom />
+ </el-icon>
+ <el-icon v-if="silencePopoverVisible" class="el-icon-right">
+   <el-icon-caret-top />
+ </el-icon>

+ import {
+   CaretBottom as ElIconCaretBottom,
+   CaretTop as ElIconCaretTop,
+   Loading as ElIconLoading,
+ } from '@element-plus/icons-vue';

+   components: {
+     ElIconCaretBottom,
+     ElIconCaretTop,
+     ElIconLoading,
+   },

- import { Notification } from 'element-ui';
+ import { ElNotification } from 'element-plus';

- Notification.error({
+ ElNotification.error({

-  :picker-options="{
-    start: '00:00',
-    step: '00:15',
-    end: '23:59'
-  }"
+  start="00:00"
+  step="00:15"
+  end="23:59"
```

* [eslint-plugin-vue](https://www.npmjs.com/package/eslint-plugin-vue)<br>
Change 7.0.0 or later

* [vue-at](https://www.npmjs.com/package/vue-at)<br>
Change 3.x.x

* [vuex-persist](https://www.npmjs.com/package/vuex-persist)<br>
[Vue 3 Support](https://github.com/championswimmer/vuex-persist/issues/224)

* [emoji-mart-vue-fast](https://www.npmjs.com/package/emoji-mart-vue-fast)<br>
```
- import { Picker, EmojiIndex } from "emoji-mart-vue-fast";
+ import { Picker, EmojiIndex } from "emoji-mart-vue-fast/src";
```

* [vue-json-pretty](https://www.npmjs.com/package/vue-json-pretty)<br>
Change 2.x.x

* [vue-prism-component](https://www.npmjs.com/package/vue-prism-component)<br>
Change 2.x.x

* [vue-native-websocket](https://www.npmjs.com/package/vue-native-websocket)<br>
Not Vue3 Support<br>
Change to [vue-native-websocket-vue3](https://www.npmjs.com/package/vue-native-websocket-vue3)

* [@riophae/vue-treeselect](https://www.npmjs.com/package/@riophae/vue-treeselect)<br>
Not Vue3 Support<br>
Change [vue3-treeselect](https://github.com/megafetis/vue3-treeselect)

* [vue-infinite-scroll](https://www.npmjs.com/package/vue-infinite-scroll)<br>
Not Vue3 Support<br>
Change [vue3-infinite-scroll-good](https://github.com/dingshaohua-cn/vue3-infinite-scroll-good)

* [vue-split-panel](https://www.npmjs.com/package/vue-split-panel)<br>
Not Vue3 Support<br>
Change [vue3-split-panel](https://www.npmjs.com/package/vue3-split-panel)

* [vue-cron-editor-buefy](https://github.com/karoletrych/vue-cron-editor)<br>
Not Vue3 Support<br>
https://github.com/karoletrych/vue-cron-editor/tree/feature/vue3-support

* [vue-query-builder](https://www.npmjs.com/package/vue-query-builder)<br>
Not Vue3 Support