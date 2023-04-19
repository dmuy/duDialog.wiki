### Vue 2
In your `app.js`
```javascript
import Vue from 'vue'
import vueDialog from '@dmuy/dialog/vue-dialog'

Vue.use(vueDialog)
```

### Vue 3
In your `app.js`
```javascript
import { createApp } from 'vue'
import vueDialog from '@dmuy/dialog/vue3-dialog'

const app = createApp({
  /* root component options */
})

app.use(vueDialog)
```

### Nuxt 2
In the `plugins` folder, create `duDialog.js` and paste the Vue 2 script above.

In `nuxt.config.js`
```javascript
export default {
  plugins: [
    '@/plugins/duDialog.js'
  ]
}
```

### Usage (Nuxt 2, Vue 2, Vue 3 Options API)
In your components or pages, you can access the `duDialog()` as `this.$duDialog()`
```javascript
// script
export default {
  mounted() {
    // default
    this.$duDialog('Title', 'This is a dialog message!')
    // with options
    this.$duDialog(null, 'Would you like to proceed?', { buttons: this.$duDialog.OK_CANCEL, okText: 'Proceed', cancelText: 'Dismiss' })
  }
}
```
### Usage (Vue 3 Composition API)
In your `<script setup>`
```javascript
import { inject } from 'vue'

const duDialog = inject('duDialog')

// then use like
duDialog('Title', 'This is a dialog message!')
```