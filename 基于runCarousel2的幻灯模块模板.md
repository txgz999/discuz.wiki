1. [本站]文章组图幻灯
```html
[loop]
<div class="container" style="margin-left: -15px; margin-right: -15px; margin-bottom: 10px; width: auto;">
    <div class="row">
        <div class="col">
            <div class='carousel slide' data-ride='carousel'>
            <div class="carousel-caption" style="margin: 0; bottom: 0; padding: 5px;">{title}</div>
</div>
        </div>
    </div>
</div>
<script type="text/javascript">
    runCarousel2('{url}', '{piclist}'.split('|'), '{picwidth}', '{picheight}', );
</script>
[/loop]

```

2. [本站]日志组图幻灯
```html
[loop]
<div class="container" style="margin-left: -15px; margin-right: -15px; margin-bottom: 10px; width: auto;">
    <div class="row">
        <div class="col">
            <div class='carousel slide' data-ride='carousel'>
            <div class="carousel-caption" style="margin: 0; bottom: 0; padding: 5px;">{title}</div>
</div>
        </div>
    </div>
</div>
<script type="text/javascript">
    runCarousel2('{url}', '{piclist}'.split('|'), '{picwidth}', '{picheight}', );
</script>
[/loop]
```

3. [本站]文章组图幻灯+标题+简介
```html
[loop]
<div class="container" style="overflow: hidden;">
    <div class="row">
      <div class="col-7">
        <div class='carousel slide' data-ride='carousel'></div>
      </div>
      <div class="col-5">
<div style="float: left; position: absolute; top: 0; left: 0; width: 95%; height: 100%;">
        <p class="h4">{title}</p>
        <p class="mt-4">{summary}</p>
</div>
      </div>
    </div>
</div>
<script type="text/javascript">
    runCarousel2('{url}', '{piclist}'.split('|'), '{picwidth}', '{picheight}');
</script>
[/loop]
```

4. [本站]日志组图幻灯+标题+简介
```html
[loop]
<div class="container" style="overflow: hidden;">
    <div class="row">
      <div class="col-7">
        <div class='carousel slide' data-ride='carousel'></div>
      </div>
      <div class="col-5">
<div style="float: left; position: absolute; top: 0; left: 0; width: 95%; height: 100%;">
        <p class="h4">{title}</p>
        <p class="mt-4">{summary}</p>
</div>
      </div>
    </div>
</div>
<script type="text/javascript">
    runCarousel2('{url}', '{piclist}'.split('|'), '{picwidth}', '{picheight}');
</script>
[/loop]
```