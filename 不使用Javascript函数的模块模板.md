1. [本站]竖立日志分类
```html
<div class="module cl xl xl1">
<style scoped>
.one {
    border: 1px solid #666;
    border-radius: 10px;
    width: 23px;  
    margin: 4px 3px;  
    line-height: 20px;  
    float: left;
    padding: 5px 2px;
    font-size: 16px;
    font-weight: bold;
    color: black;
}

.one a {
    text-decoration: none;
}
</style>
<div class="one" style="color: white; border: 0; background-color: green; ">分类博文</div>
<div class="one"><a href="home.php?mod=space&do=blog&view=all" title="全部博文" target="_blank">全部博文</a></div>
[loop]
<div class="one"><a href="{url}" title="{title}"{target}>{title}</a></div>
[/loop]
</div>
```

2. [本站]动态显示
```html
<div class="module cl xl xl1">
<style scoped>b {font-weight: normal !important;}</style>
[loop]
<div style="margin: 4px 4px 4px 6px; border-bottom: #ccc 1px dashed"><img src="{pic}" /> {title}
<span class="xg1">{dateline}</span>
<div style="max-height: 18px; overflow: hidden;">{summary}</div>
</div>
[/loop]
</div>
```