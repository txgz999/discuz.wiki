Ajax函数定义在Discuz一个最基础的javascript文件 [static/js/common.js](https://github.com/codersclub/DiscuzX/blob/34d83a7989e32fea53881095102e3d1c8383a384/upload/static/js/common.js#L204) 里。它既包装了浏览器提供AJAX功能的XMLHttpRequest物体，也包装了IE7.0以前提供类似功能的ActiveX控件， 参见 https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/Using_XMLHttpRequest_in_IE6。所以它支持多种浏览器。

Ajax函数的定义里造了一个物体，并赋予那个物体多个方法，最后返回那个物体。在Discuz源码里多将Ajax当成类的构造函数来使用，有93处之多。但其实这种做法没有意义，因为这个函数就是个普通的函数，它的作用就是构造和返回一个具有一定方法的物体。在Discuz里也有3处将它做为普通函数使用，在 [static/js/forum.js](https://github.com/codersclub/DiscuzX/blob/34d83a7989e32fea53881095102e3d1c8383a384/upload/static/js/forum.js#L643) 里就有一处。关于javascript里允许在类构造函数里返回物体的做法见 https://javascript.info/constructor-new#return-from-constructors 里的说明。

Ajax函数接受两个参数：
1. recvType: 服务器返回内容的格式，可以是JSON, HTML和XML，默认是XML
1. waitId: 用于表示浏览器正在等待服务器回复状态的一个DOM元素的标识符

这两个参数都不是必须的。这个函数构造了一个提供多种AJAX功能的方法的物体，所以我们通过调用Ajax函数得到一个提供AJAX功能的物体（我下文中称它为aj），并进而调用该物体的提供AJAX功能的方法。

> Ajax函数 -> aj物体 -> XMLHttpRequest物体

