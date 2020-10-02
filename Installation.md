## NPM
Install via npm:
```
npm i @dmuy/dialog
```

Include in your app
```javascript
import '@dmuy/dialog/dist/duDialog.css'
import duDialog from '@dmuy/dialog'
```

## CDN
Use the following if you don't want to host the `js` and `css` files:
```
https://cdn.jsdelivr.net/gh/dmuy/duDialog@{version}/dist/duDialog.css
https://cdn.jsdelivr.net/gh/dmuy/duDialog@{version}/dist/duDialog.js
```
Minified version:
```
https://cdn.jsdelivr.net/gh/dmuy/duDialog@{version}/dist/duDialog.min.css
https://cdn.jsdelivr.net/gh/dmuy/duDialog@{version}/dist/duDialog.min.js
```
***Note: Replace `{version}` with the version you want to use.***

[Learn more about the CDN](https://www.jsdelivr.com/features#gh)

## Self Hosting
Copy `duDialog.css` and `duDialog.js` (or the minified versions `*.min.js` and `*.min.css`) in the `dist` folder and include in your app:
```html
<link rel="stylesheet" type="text/css" href="{path-to}/duDialog.css">
<script type="text/javascript" src="{path-to}/duDialog.js"></script>
```
***Note: Replace `{path-to}` with the absolute or relative path to where you copied the css and js files.***