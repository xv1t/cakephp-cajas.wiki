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

Separate JS code to other file with `.ctp.js` extension. And you do not forget where place of JS code for CTP element.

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

## What Cajax doing?

Prepared by you
1. Load plugin "Cajax"
2. Add a Helper to View class
3. After the edit your project run `bin/cake cajax build` or run daemon watcher for changing JS files on the fly `vendor/xv1t/cakephp-cajas/bin/cajas_daemon`
4. All your JS files was syntax javascript cheking by `nodejs`, please monitoring console messages

Cajax create or update JS files: 

1. webroot/js/cajax.js, 
3. webroot/js/cajax.test.js

Test js for file with extenssions, for example `index.ctp.test.js` for testing and developing

Add a script URL to your layout

## Embedding to layout

Before `</head>` add a code:
```php
    <?= $this->Html->script('cajas') ?>
    <?= $this->Html->script('cajas.test') ?>
```

Add to layout code after the `</body>`
```php
<script>
<?= $this->fetch('cajas_after_script'); ?>
</script>
```
