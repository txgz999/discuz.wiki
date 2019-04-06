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
