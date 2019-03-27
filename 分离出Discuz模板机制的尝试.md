本文总结下近期和网友carry0987的讨论：如何将Discuz的模板机制从Discuz系统里剥离出来，用于任何PHP网站上去。这事过去就有人做过，找到 Akon(番茄红了)十年前写的[＂Discuz 模板类下载 分离自Discuz＂](http://www.21andy.com/new/20180305/998.html)，但是因为源于较早版本的Discuz，所以不支持PHP7。所以我从Discuz3.4版里又重新将与模板机制有关的代码剥离里一遍。

Discuz开发组的lengke讨论过Discuz的模板机制 [http://www.cnblogs.com/lengke/archive/2009/12/07/1618840.html](http://www.cnblogs.com/lengke/archive/2009/12/07/1618840.html)，他说：

> 我们需要模板来做什么？
> 分离程序与界面，为程序开发以及后期维护提供方便。


在Discuz里提供模板机制支持的文件主要是两个：

1) source/function/function_core.php

它包含了一个名叫函数template，这是模板机制的入口。脚本文件通过调用这个函数来使用模板:
```php
include_once template("home/spacecp_blog");
```
这个函数被调用时会检查该模板的缓存文件是否存在，源文件是缓存文件生成后是否有过改动。如果有必要的话，它会调用下面说的template类来生成缓存文件。

2) source/class/class_template.php

解析模板源文件来产生缓存文件的工作是由这个文件里的template类实现的。其中的parse_template函数是模板机制的主干。它解析了所支持的各种模板标签，将它们的内容转化成PHP代码放在缓存文件里。

所以我做的主要工作就是从Discuz的这两个文件里拷贝出与模板有关的代码，也去掉了些只在Discuz环境下适用的代码。剥离出的代码支持下面的模板标签：

支持的标签 | 不支持的标签
--------- | -----------
* block
* echo
* eval
* if/elseif/else
* lang
* loop
* template
* subtemplate
| 
* ad
* avatar
* block/1, block/2, et al
* blockdata/1, blockdata/2, et al
* csstemplate
* date
* hook


下面着重介绍下我的程序与原来模板机制用法的细微不同之处：

##### 1. 添加css标签

Discuz支持一个叫csstemplate的标签，它的作用是从一个名叫module.css的CSS母版文件里生成各个网页所需的风格部分的CSS文件。这是个很好的功能。但是在Discuz外我们需要一个灵活而简单的办法在模板里加上现成的CSS文件。这就是按carry0987的建议加上的css标签。和直接在模板里用html的语法加CSS文件的做法相比，它产生的CSS文件url带着timestamp，而且当这个CSS文件被改动后，模板缓存文件会自动更新这个路经，所以用户浏览器就会下载更新后的css文件。

##### 2. 有关lang标签

虽然Discuz模板支持使用语言包，但是并不让单个模板文件指明使用哪些个语言包文件，而是设立了模板可以使用哪些语言包文件的规则：它可以使用语言包根目录里的lang_template.php文件，以及下一层与该模板文件所在的模板文件根目录的第一层子目录同名的目录里的lang_template.php文件。我的程序也沿用了这个规则，但是允许每一层都提供lang_template.php文件。例如在模板根目录下的模板文件level1/level2/level3/test.htm 可以使用四个语言包根目录下的下列四个语言包文件：lang_template.php；level1/lang_template.php；level1/level2/lang_template.php 和
level1/level2/level3/lang_template.php。另外在Discuz系统里语言包文件如果变了，Discuz并不会更新用到它的缓存文件。只有去管理中心里点击更新缓存按钮，变动后的语言包内容才会显示在网页上。在我的程序里当语言包文件被改动后，模板缓存文件会自动更新（在下节详述）。

<br><br>

<b>3. 自动检测和使用更新的CSS内容和语言包内容</b><br>
在一定设置下（在设置文件里将tplrefresh设为１），Discuz在使用模板前会用文件最后修改时间来判断缓存文件生成后，源文件是否有变化。如果发现源文件更新的话，就会重新生成并使用缓存文件。但是子模板的内容是嵌入进使用它的模板里的，如果单单子模板更新了，主模板如何能得知它需要嵌入新的子模板内容呢？ Discuz想到了这点，在（主）模板缓存文件的头部加上了对它包含的各个子模板文件是否改动过的检查。如果发现任何一个子模板文件在（主）模板缓存文件生成后有改动，就重新生成这个缓存文件。由于该缓存文件的内容已经被放在内存上在执行，新的缓存文件保存在硬盘上。所以这次执行的还是旧的缓存文件，新的缓存文件要等下次用到该模板时才会被使用。事实上有关子模板的更新办法同样适合于模板用到的其它资源：CSS文件和语言包文件。所以我的程序就是按这个办法在CSS文件和语言包文件有变动时自动更新主模板缓存的。


要想在模板用到的那些资源有变动时，立刻就更新和使用新的缓存文件的话，我们需要把这模板依赖哪些资源文件这个信息单独存放（放在数据库里或用对每个模板用一个单独的文件来记录这些信息），在使用缓存文件之前，先检查那些文件是否有变，如果有，先更新缓存文件再执行。


下载链接： <a href="http://www.bian-wang.com/discuz/data/userupload/10005/dztemplate.zip" target="_blank">http://www.bian-wang.com/discuz/data/userupload/10005/dztemplate.zip</a><br>

05/31/2018 更新：加了js标签
