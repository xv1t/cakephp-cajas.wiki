# Separate your HTML/CTP logic and JavaScript

Classic method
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
