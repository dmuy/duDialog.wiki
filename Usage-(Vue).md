In your `app.js`
```javascript
import Vue from 'vue'
import vueDialog from '@dmuy/dialog/vue-dialog'

Vue.use(vueDialog)
```

### Nuxt
In the `plugins` folder, create `duDialog.js` and paste the script above.

In `nuxt.config.js`
```javascript
export default {
  plugins: [
    '@/plugins/duDialog.js'
  ]
}
```

### Usage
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