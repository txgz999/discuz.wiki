1. [本站]日志标题作者滚动
```html
<div class="module cl xl xl1 rollingup" style="overflow: hidden; height: 200px;"">
    <ul class="items">
        [loop]
        <li>
            <a href="home.php?mod=space&uid={uid}" title="{username}" c="1"{target}>{username}</a>: 
            <a href="{url}"{target}>{title}</a>
        </li>
        [/loop]
    </ul>
</div>
<script>
    rollUp('rollingup');
</script>
```