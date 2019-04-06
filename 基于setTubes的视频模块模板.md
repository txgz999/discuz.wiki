1. [本站]文章油管展示
```html
<div class="module cl xld">
    <div class="tubes">
        [loop] 
        <div class="item" data="{tubelist}" style="width: 300px; padding: 5px;">
            <div class="embed-responsive embed-responsive-16by9">
                <iframe class="embed-responsive-item" allowfullscreen></iframe>
            </div>
            <p style="height: 24px; overflow: hidden;"><a href="{url}" title="{title}" class="title">{title}</a></p>
        </div>
        [/loop]
    </div>
    <script>
        setTubes('tubes');
    </script>
</div>
```

2. [本站]日志油管展示
```html
<div class="module cl xld">
    <div class="tubes">
        [loop] 
        <div class="item" data="{tubelist}" style="width: 300px; padding: 5px;">
            <div class="embed-responsive embed-responsive-16by9">
                <iframe class="embed-responsive-item" allowfullscreen></iframe>
            </div>
            <p style="height: 24px; overflow: hidden;" class="title">
                <a href="home.php?mod=space&uid={uid}"{target}>{username}</a>: 
                <a href="{url}" title="{title}">{title}</a>
            </p>
        </div>
        [/loop]
    </div>
    <script>
        setTubes('tubes');
    </script>
</div>
```

3. [本站]记录油管展示
```html
<div class="module cl xld">
    <div class="tubes">
        [loop] 
        <div class="item" data="{tubelist}" style="width: 300px; padding: 5px;">
            <div class="embed-responsive embed-responsive-16by9">
                <iframe class="embed-responsive-item" allowfullscreen></iframe>
            </div>
        </div>
        [/loop]
    </div>
    <script>
        setTubes('tubes');
    </script>
</div>
```