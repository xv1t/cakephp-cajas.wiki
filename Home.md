# Separate your HTML/CTP logic and JavaScript

## Classic method 1 with jQuery
```php
<form>
  <button id="button1"></button>
</form>
<script>
  $(function() {
    $('$button1').click(function(){
       alert('clicked!');
    })
  }
)
</script>
```

Classic method with Vue
```php
<div class="app">
  <button @click="btn1Click">{{ label }}</button>
</div>
<script>
new Vue({
  el: '#app',
  data: {
    label: 'Click me'
  },
  methods: {
    btn1Click(){
      alert('It s clicked!');
    }
  }
});
</script>
```
## Classic method 2
Create one big JS file and all function put to them.

## Cajax method

`Template/Users/index.ctp`
```php
<div class="app">
  <button @click="btn1Click">{{ label }}</button>
</div>
```
`Template/Users/index.ctp.js`
```javascript
new Vue({
  el: '#app',
  data: {
    label: 'Click me'
  },
  methods: {
    btn1Click(){
      alert('It s clicked!');
    }
  }
});
```