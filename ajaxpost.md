Discuz系统里的AJAX post功能是由函数_ajaxpost提供的。这个函数被包装在另一个函数ajaxpost里使用。这个包装的作用是使得这个函数只在需要使用它的网页才会被引入。

函数_ajaxpost定义在文件 [static/js/ajax.js](https://github.com/codersclub/DiscuzX/blob/34d83a7989e32fea53881095102e3d1c8383a384/upload/static/js/ajax.js#L47) 内。 它接受下列六个参数值： 
1. formid：要提交的表单的标识符
1. showid: 显示服务器返回信息的DOM元素的标识符
1. waitid：也许曾经是做为一个用于显示浏览器正在等待服务器回复的DOM元素的标识符，但在当前版本（3.4)里并没使用。当前版本通过调用showloading函数，在等待服务器回复期间在页面右上角显示红底白字的"请稍候..."字样
1. showidclass：一般用于赋予showid指向的那个DOM元素一个风格类名，特例是如果它的值是onerror的话，服务器回复里的信息部分会显示在对话框里，显示三秒后自动消失
1. submitbtn： 一个在浏览器等待服务器回复时需要禁用的按钮的标识符
1. recall：一个在收到服务器回复后需要调用的函数

包装_ajaxpost的函数ajaxpost则定义在 static/js/common.js 里。该文件被所有网页引入。ajaxpost和_ajaxpost有同样的参数。它在Discuz源码里被使用了一百余处。在使用时一般只赋予部分参数值，其中最常见的使用方式是赋予前两个参数值。