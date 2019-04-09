1. [本站]文章组图移动显示
```html
[loop]
<div style="margin-bottom: 10px;">
    <div class="rollingleft2" style="overflow: hidden; width: 100%;">
        <table cellpadding="0" cellspacing="0" border="0">
            <tr>
                <td class="items" valign="top" align="center">
                    <table cellpadding="2" cellspacing="0" border="0">
                        <tr align="center">
                            <td class="item-template" data="{piclist}">
                                <a href="{url}"{target}>
                                    <img style="height: {picheight}px;" />
                                </a>
                             </td>
                        </tr>
                    </table>
                </td>
            </tr>
        </table>
    </div>
    <p class="title">{title}</p>
</div>
[/loop]
<script>
    rollLeft2('rollingleft2');
</script>
```

2. [本站]日志组图移动显示
```html
[loop]
<div style="margin-bottom: 10px;">
    <div class="rollingleft2" style="overflow: hidden; width: 100%;">
        <table cellpadding="0" cellspacing="0" border="0">
            <tr>
                <td class="items" valign="top" align="center">
                    <table cellpadding="2" cellspacing="0" border="0">
                        <tr align="center">
                            <td class="item-template" data="{piclist}">
                                <a href="{url}"{target}>
                                    <img style="height: {picheight}px;" />
                                </a>
                             </td>
                        </tr>
                    </table>
                </td>
            </tr>
        </table>
    </div>
    <p class="title"><a href="home.php?mod=space&uid={uid}"{target}>{username}</a>:<a href="{url}"{target}>{title}</a></p>
</div>
[/loop]
<script>
    rollLeft2('rollingleft2');
</script>
```