To create a dialog, just call `duDialog()`:
```javascript
// initializes the dialog with default options (and default action button - OK button)
new duDialog('Title', 'This is a dialog message.');
```
![alt text](https://i.imgur.com/BRqZqUD.png "Information dialog")

```javascript
// initializes the dialog with no title/header, and OK (display text is 'Proceed') and CANCEL buttons;
// with a callback function on OK button click
new duDialog(null, 'This action cannot be undone, proceed?', {
  buttons: duDialog.OK_CANCEL,
  okText: 'Proceed',
  callbacks: {
    okClick: function(){
      // do something
      this.hide();  // hides the dialog
    }
  }
});
```
![alt text](https://i.imgur.com/b0jmCzy.png "Confirmation dialog")
![alt text](https://i.imgur.com/WdNqIt5.png "Confirmation dialog (dark)")

You can combine different configurations to get what you need for a dialog.
```javascript
// You can do this if you want to initialize a dialog for later use;
// 'type' parameter is optional so i can specify the configuration after the message parameter
// 'init: true' means that this is only initialization (dialog will not be shown unless you call '[dialog object].show()')
var dlg = new duDialog('Title', 'This is a dialog message.', { init: true });
```

## Selection Dialog
Default item object format. When used you don't have to specify the `valueField` and `textField` configurations.
```javascript
{
  item: 'Item',   // item display text
  value: 'Value'  // item value
}
```
### Grouped Items
```javascript
{
  group: 'Group name',
  items: [...item object format here]
}
```

## Single select
On the `message` parameter, specify an array of string or object and set `selection` configuration to `true`.
```javascript
new duDialog('Select fruit', ['Apple', 'Banana', 'Mango', 'Orange', 'Strawberry'], {
  selection: true, 
  callbacks: {
    // e - event
    // i - selected item (string or object)
    itemSelect: function(e, i){
      // this.value - value of the selected item (i.e 'Apple', 'Banana', etct)
    }
  }
});

// custom item object; default object is { item: 'Item', value: 'value' }
new duDialog('Select fruit', 
  [{ name: 'Apple', id: 1 }, { name: 'Banana', id: 2 }, { name: 'Mango', id: 3 }, { name: 'Orange', id: 4 }, { name: 'Strawberry', id: 5 }], 
  {
    selection: true,
    textField: 'name',  // since 'item' is not in the object, specify 'name' or any varialbe in the object you want as display text
    valueField: 'id',   // since 'value' is not in the object, specify 'id' or any variable in the object you want as the value
    callbacks: {
      itemSelect: function(e, i){
        // this.value - value of the selected item; in this case fruit 'id'
      }
    }
  });
```
![alt text](https://i.imgur.com/fEgkxNW.png "Single select dialog")

## Multiple select
To enable multiple selection, set `multiple` configuration to `true`.
```javascript
new duDialog('Select fruits', 
  [{ name: 'Apple', id: 1 }, { name: 'Banana', id: 2 }, { name: 'Mango', id: 3 }, { name: 'Orange', id: 4 }, { name: 'Strawberry', id: 5 }], 
  {
    selection: true, multiple: true,
    textField: 'name',  // since 'item' is not in the object, specify 'name' or any varialbe in the object you want as display text
    valueField: 'id',   // since 'value' is not in the object, specify 'id' or any variable in the object you want as the value
    callbacks: {
      // i - array of selected items (string or object)
      itemSelect: function(e, i){
        // this.value - value array of the selected items; in this case array of fruit 'id'
      }
    }
  });
```
![alt text](https://i.imgur.com/LR1Zffx.png "Multiple select dialog")
![alt text](https://i.imgur.com/gutG6GD.png "Multiple select dialog (dark)")

**Note: Action buttons are enforced for selection dialog, you don't need to specify the dialog action buttons ('type' duDialog paramter) if `selection: true`.**

## Customize rendering
```javascript
// assuming item source is like this: { id: 1, desc: 'Mango', caption: 'This is a juicy mango' }
callbacks: {
  itemRender: function(i){
    return '<span class="fruit-name">' + i.desc + '</span><span class="fruit-caption">' + i.caption + '</span>';
  }
}
```
*Note: Should add custom css for `.fruit-name` and `.fruit-caption` to adjust the item display.*

## Customize search
```javascript
// assuming item source is like this: { id: 1, desc: 'Mango', caption: 'This is a juicy mango' }
callbacks: {
  onSearch: function(i, k){
    var query = k.toLowerCase();
    // search items thru 'desc' and 'caption'
    return i.desc.toLowerCase().indexOf(query) >= 0 || i.caption.toLowerCase().indexOf(query) >= 0;
  }
}
```

## Remember
Comment or remove the line shown below in the css file if you already have a link to the Roboto font.
```css
@import url('https://fonts.googleapis.com/css?family=Roboto:400,500');
```