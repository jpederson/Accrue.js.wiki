1. Include jQuery (recommend latest) and `jquery.accrue.min.js`. This is the only file you need from the repo - the CSS is only for the demo page.
2. Create a calculator div, select it, and call the accrue function on it. Like so:
```html
<div class="calculator"></div>
<script>
$(document).ready(function(){
    $(".calculator").accrue();
});
</script>
```