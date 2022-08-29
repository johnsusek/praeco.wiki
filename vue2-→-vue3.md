**npm package**

* [vue](https://www.npmjs.com/package/vue)<br>
Change 3.x<br>
https://v3-migration.vuejs.org/

* [vue-router](https://www.npmjs.com/package/vue-router)<br>
Change 4.x

* [vuex](https://www.npmjs.com/package/vuex)<br>
Change 4.x

* [vue-template-compiler](https://www.npmjs.com/package/vue-template-compiler)<br>
Change @vue/compiler-sfc

* [element-ui](https://www.npmjs.com/package/element-ui)<br>
Change to [Element Plus](https://github.com/element-plus/element-plus)<br>
https://element-plus.org/en-US/guide/migration.html

* [eslint-plugin-vue](https://www.npmjs.com/package/eslint-plugin-vue)<br>
Change 7.0.0 or later

* [vue-at](https://www.npmjs.com/package/vue-at)<br>
Change 3.x.x

* [vuex-persist](https://www.npmjs.com/package/vuex-persist)<br>
[Vue 3 Support](https://github.com/championswimmer/vuex-persist/issues/224)

* [emoji-mart-vue-fast](https://www.npmjs.com/package/emoji-mart-vue-fast)<br>
```
import { Picker, EmojiIndex } from "emoji-mart-vue-fast";
↓
import { Picker, EmojiIndex } from "emoji-mart-vue-fast/src";
```

* [vue-json-pretty](https://www.npmjs.com/package/vue-json-pretty)<br>
Change 2.x.x

* [vue-prism-component](https://www.npmjs.com/package/vue-prism-component)<br>
Change 2.x.x

* [vue-native-websocket](https://www.npmjs.com/package/vue-native-websocket)<br>
Change [vue-native-websocket-vue3](https://www.npmjs.com/package/vue-native-websocket-vue3)

* [@riophae/vue-treeselect](https://www.npmjs.com/package/@riophae/vue-treeselect)<br>
Change to [vue3-treeselect](https://github.com/megafetis/vue3-treeselect)

* [vue-infinite-scroll](https://www.npmjs.com/package/vue-infinite-scroll)<br>
Not Vue3 Support<br>
[vue3-infinite-scroll-good](https://github.com/dingshaohua-cn/vue3-infinite-scroll-good)

* [vue-split-panel](https://www.npmjs.com/package/vue-split-panel)<br>
Change [vue3-split-panel](https://www.npmjs.com/package/vue3-split-panel)

* [vue-cron-editor-buefy](https://github.com/karoletrych/vue-cron-editor)<br>
Not Vue3 Support<br>
https://github.com/karoletrych/vue-cron-editor/tree/feature/vue3-support

* [vue-query-builder](https://www.npmjs.com/package/vue-query-builder)<br>
Not Vue3 Support

**router.js**

before
```
import Router from 'vue-router';

export default new Router({
  mode: 'history',
  base: process.env.BASE_URL,
・
・
・
});
```
after
```
import { createRouter, createWebHistory } from "vue-router";

const router = createRouter({
  history: createWebHistory(process.env.BASE_URL),
・
・
・
});
export default router;
```

**store/index.js**

before
```
import VuexPersistence from 'vuex-persist';
import Vue from 'vue';
import Vuex from 'vuex';
import configs from './configs';
import server from './server';
import metadata from './metadata';
import appconfig from './appconfig';
import elastalert from './elastalert';
import config from './config';
import ui from './ui';

Vue.use(Vuex);

const vuexLocal = new VuexPersistence({
  storage: window.localStorage,
  reducer: state => ({ ui: state.ui }),
  key: 'praeco-vuex'
});

export default new Vuex.Store({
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

after
```
import { VuexPersistence } from 'vuex-persist';
import { createStore } from 'vuex';
import configs from './configs';
import server from './server';
import metadata from './metadata';
import appconfig from './appconfig';
import elastalert from './elastalert';
import config from './config';
import ui from './ui';

const vuexLocal = new VuexPersistence({
  storage: window.localStorage,
  reducer: state => ({ ui: state.ui }),
  key: 'praeco-vuex'
});

export default createStore({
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

**destroyed→unmounted**

* components/DateTime.vue
* components/config/ConfigTest.vue
* ConfigBuilder.vue