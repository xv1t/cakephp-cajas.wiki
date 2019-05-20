# Unique id for template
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