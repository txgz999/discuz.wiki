1. [本站]日志标题图片滚动
```html
<div class="rollingleft" style="overflow: hidden; width: 100%;">
    <table cellpadding="0" cellspacing="0" border="0">
        <tr>
            <td class="items" valign="top" align="center">
                <table cellpadding="2" cellspacing="0" border="0">
                    <tr align="center">
                        [loop]
                        <td>
                            <a href="{url}"{target}><img src="{pic}" style="height: {picheight}px" /></a>
                            <p class="title">{title}</p>
                        </td>
                        [/loop]
                    </tr>
                </table>
            </td>
        </tr>
    </table>
</div>
<script>
    rollLeft('rollingleft');
</script>
```