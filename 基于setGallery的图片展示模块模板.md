1. [本站]文章不定宽度封面展示
```html
<div class="module cl">
    <div class="gallery">
        [loop]
        <a class="item" style="position: absolute;" style="position: absolute;" href="{url}"{target}>
            <img src="{pic}" style="height: {picheight}px">
            <div style="background: rgba(0,0,0,0.3); color: white; font-size: 13px; position: absolute; left: 0; bottom: 0px; margin: 1px; height: 16px; overflow: hidden; width: 100%;">{title}</div>
        </a>
        [/loop]
    </div>
</div>
<script>
    setGallery('gallery', 2);
</script>
```

2. [本站]日志不定宽度封面展示
```html
<div class="module cl">
    <div class="gallery">
        [loop]
        <a class="item" style="position: absolute;" style="position: absolute;" href="{url}"{target}>
            <img src="{pic}" style="height: {picheight}px">
            <div style="background: rgba(0,0,0,0.3); color: white; font-size: 13px; position: absolute; left: 0; bottom: 0px; margin: 1px; height: 16px; overflow: hidden; width: 100%;">{title}</div>
        </a>
        [/loop]
    </div>
</div>
<script>
    setGallery('gallery');
</script>
```

1. [本站]记录图片展示
```html
<div class="module cl xld">
    <div class="gallery">
        [loop] 
        <div class="item" data="{piclist}">
            <a href="{url}"{target}><img></a>
        </div>
        [/loop]
    </div>
    <script>
        setGallery('gallery', 0, 150);
    </script>
</div>
```
