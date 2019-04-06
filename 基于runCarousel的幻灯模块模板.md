1. [本站]文章图片幻灯
```html
<div class="carousel slide" data-ride="carousel">
    <ol class="carousel-indicators"></ol>
    <div class="carousel-inner">          
[loop]
        <div class="carousel-item">
            <a href="{url}"{target}>
                <img class="d-block w-100 " src="{pic}" style="height: {picheight}px;">
            </a>
            <div class="carousel-caption">
                {title}
            </div>
        </div>
[/loop]
    </div>
    <a class="carousel-control-prev" role="button" data-slide="prev">
        <span class="carousel-control-prev-icon"></span>
    </a>
    <a class="carousel-control-next" role="button" data-slide="next">
        <span class="carousel-control-next-icon"></span>
    </a>
</div>
<script type="text/javascript">
    runCarousel();
</script>
```

2. [本站]日志图片幻灯
```html
<div class="carousel slide" data-ride="carousel">
    <ol class="carousel-indicators"></ol>
    <div class="carousel-inner">          
[loop]
        <div class="carousel-item">
            <a href="{url}"{target}>
                <img class="d-block w-100 " src="{pic}" style="height: {picheight}px;">
            </a>
            <div class="carousel-caption">
                {title}
            </div>
        </div>
[/loop]
    </div>
    <a class="carousel-control-prev" role="button" data-slide="prev">
        <span class="carousel-control-prev-icon"></span>
    </a>
    <a class="carousel-control-next" role="button" data-slide="next">
        <span class="carousel-control-next-icon"></span>
    </a>
</div>
<script type="text/javascript">
    runCarousel();
</script>
```