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

2. [本站]记录作者内容滚动
```html
<div class="module cl rollingup" style="overflow: hidden; height: 200px;">
    <ul class="items">
        [loop]
	<li><a href="{url}"{target}>{title}</a></li>
        [/loop]
    </ul>
</div>
<script>
    rollUp('rollingup');
</script>
```

3. [本站]动态滚动显示
```html
<div class="rollingup module cl xl xl1" style="overflow: hidden; height: 200px;">
    <style scoped>b {font-weight: normal !important;}</style>
    <div class="items">
        [loop]
        <div style="margin: 4px 4px 4px 6px; border-bottom: #ccc 1px dashed">
            <img src="{pic}" /> {title}
            <span class="xg1">{dateline}</span>
            <div style="max-height: 18px; overflow: hidden;">{summary}</div>
        </div>
        [/loop]
    </div>
</div>
<script>
    rollUp('rollingup');
</script>
```