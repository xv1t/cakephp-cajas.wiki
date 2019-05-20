# Unique id for template

Code retrurn a unique id for this template, for example `cajas-5ce268bfb89c0-id`
```php
$this->Cajas->id(__FILE__)
```
And in whole one ctp template, id was constant!

For your orientation in code and elements
`index.ctp`
```php
<div id=<?= $this->Cajas->id(__FILE__) ?>>
  <button @click="clickBtn">Click1</button>
</div>
```

Vue example `index.ctp.js`
```js
new Vue({
  el: '#' + id,
  methods: {
    clickBtn(){
      alert('Cajax')
    }
  }
})
```

jQuery example
```js
$(function(){
  $('#' + id).find('button).click(function(){
    alert('Cajax');
  })
})
```

After the build, application see to page code block, where `<?= $this->fetch('cajas_after_script'); ?>`
Auto generated code sample, cajax automatically added a functions for all used templates in the current layout.
```html
</body>
<script>
cajas_Users_index('cajas-5ce268bfb89c0-id');
</script>
```