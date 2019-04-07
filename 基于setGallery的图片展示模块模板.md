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

3. [本站]文章组图展示
```html
<div class="module cl xld">
    [loop]
    <div style="text-align: center; font-weight: bold; font-size: 18px; margin-bottom: 4px;">
        <em><a href="{url}"{target}>{title}</a></em>
    </div>
    <div class="gallery">
        <div class="item-template" data="{piclist}">
            <a href="{url}"{target}><img></a>
        </div>
    </div>
    <script>
        setGallery('gallery', 0, {picheight});
    </script>
    [/loop]
</div>
```

4. [本站]日志组图展示
```html
<div class="module cl xld">
    [loop]
    <div style="text-align: center; font-weight: bold; font-size: 18px; margin-bottom: 4px;">
        <em><a href="home.php?mod=space&uid={uid}"{target}>{username}</a>:<a href="{url}"{target}>{title}</a></em>
    </div>
    <div class="gallery">
        <div class="item-template" data="{piclist}">
            <a href="{url}"{target}><img></a>
        </div>
    </div>
    <script>
        setGallery('gallery', 0, {picheight});
    </script>
    [/loop]
</div>
```

5. [本站]记录图片展示
```html
<div class="module cl xld">
    <div class="gallery">
        [loop] 
        <div class="item-template" data="{piclist}">
            <a href="{url}"{target}><img></a>
        </div>
        [/loop]
    </div>
    <script>
        setGallery('gallery', 0, 150);
    </script>
</div>
```
