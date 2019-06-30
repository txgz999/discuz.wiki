答网友牛肉炖土豆问：如何在主题页里显示当前主题在主题列表所在的页上的所有主题
http://www.bian-wang.com/discuz/home.php?mod=space&uid=10744&do=blog&id=2085

１）得到该主题所在的页数和该页上的全部主题
在文件 source/class/table/table_forum_thread.php 里添加一个函数 get_threads_on_same_page：
```php
public function get_threads_on_same_page($tid, $tableid, $threads_per_page) {
  $data = array();
  $thread = $this->fetch($tid, $tableid);
  if($thread) {
    $fid = $thread['fid'];
    $displayorder = $thread['displayorder'];
    $lastpost = $thread['lastpost'];
    $rownumber = DB::result_first("SELECT COUNT(*) FROM ".DB::table($this->get_table_name($tableid))." WHERE fid=$fid AND displayorder IN (0,1,2,3,4) AND (displayorder>$displayorder OR (displayorder=$displayorder AND lastpost>$lastpost)) ORDER BY displayorder DESC, lastpost DESC");
    $query = DB::fetch_all("SELECT * FROM ".DB::table($this->get_table_name($tableid))." WHERE fid=$fid AND displayorder IN (0,1,2,3,4) AND displayorder=$displayorder AND lastpost=$lastpost ORDER BY displayorder DESC, lastpost DESC");
    foreach ($query as $athread) {
      $rownumber++;
      if ($athread['tid'] == $tid) break;
    }
    $page = (int) (($rownumber-1) /$threads_per_page)+1;
    $start = ($page - 1) * $threads_per_page;
    $data = DB::fetch_all("SELECT * FROM ".DB::table($this->get_table_name($tableid))." WHERE fid=$fid AND displayorder IN (0,1,2,3,4) ORDER BY displayorder DESC, lastpost DESC ".DB::limit($start, $threads_per_page));
  }  
  return $data;
}
```
(其中得到主题列表的代码源于source/module/forum/forum_forumdisplay.php)

２）在主题页对应的脚本文件 source/module/forum/forum_viewthread.php 里调用这个函数来得到主题列表。在该文件里的适当地方加入
```php
$threadlist = C::t('forum_thread')->get_threads_on_same_page($_G['tid'], 0, $_G['tpp']);
```

３）在主题页对应的模板文件 template/default/forum/viewthread.htm 里显示该列表，下面的代码仅为示范，要改进的话建议参考 template/default/forum/forumdisplay_list.htm:
```html
<ul>
  <!--{loop $threadlist $thread}-->				
  <li>
    <a href="forum.php?mod=viewthread&tid=$thread[tid]">$thread[subject]</a>
  </li>
  <!--{/loop}-->
</ul>
```

### 在主题列表处加个翻页器

网友希望在新加的主题列表旁加个翻页器。从他给的示范提问网页看，点击那里翻页后回到了主题列表页。要做到这点，最好对前面的代码重组下。所以下面的代码取代了上面的所有代码。

１）得到该主题所在的页数和该页上的全部主题
在文件 source/class/table/table_forum_thread.php 里添加一个函数 get_threads_on_same_page：
```php
public function get_thread_rownumber($tid, $tableid) {
    $thread = $this->fetch($tid, $tableid);
    if(!$thread) return 0;
    $fid = $thread['fid'];
    $displayorder = $thread['displayorder'];
    $lastpost = $thread['lastpost'];
    $rownumber = DB::result_first("SELECT COUNT(*) FROM ".DB::table($this->get_table_name($tableid))." WHERE fid=$fid AND displayorder IN (0,1,2,3,4) AND (displayorder>$displayorder OR (displayorder=$displayorder AND lastpost>$lastpost)) ORDER BY displayorder DESC, lastpost DESC");
    $query = DB::fetch_all("SELECT * FROM ".DB::table($this->get_table_name($tableid))." WHERE fid=$fid AND displayorder IN (0,1,2,3,4) AND displayorder=$displayorder AND lastpost=$lastpost ORDER BY displayorder DESC, lastpost DESC");
    foreach ($query as $athread) {
        $rownumber++;
        if ($athread['tid'] == $tid) break;
    }
    return $rownumber;
}
```
(其中得到主题列表的代码源于source/module/forum/forum_forumdisplay.php)

２）在主题页对应的脚本文件 source/module/forum/forum_viewthread.php 里调用这个函数来得到主题列表及其翻页器。在该文件里的适当地方加入
```php
$rownumber = C::t('forum_thread')->get_thread_rownumber($_G['tid'], 0);
$page = (int) (($rownumber-1) / $_G['tpp'])+1;
$start_limit = ($page - 1) * $_G['tpp'];
$thread = C::t('forum_thread')->fetch($_G['tid'], 0);
$fid = $thread['fid'];
$filterarr = array ('inforum' => $fid);
$threadlist = C::t('forum_thread')->fetch_all_search($filterarr, 0, $start_limit, $_G['tpp'], 'displayorder DESC, lastpost DESC', '', '');
$multithreadlistpage = multi($_G['forum']['threads'], $_G['tpp'], $page, "forum.php?mod=forumdisplay&fid=$fid", $_G['setting']['threadmaxpages']);
```

３）在主题页对应的模板文件 template/default/forum/viewthread.htm 里显示该列表及其翻页器，下面的代码仅为示范，要改进的话建议参考 template/default/forum/forumdisplay_list.htm:
```html
<ul>
  <!--{loop $threadlist $thread}-->				
  <li>
    <a href="forum.php?mod=viewthread&tid=$thread[tid]">$thread[subject]</a>
  </li>
  <!--{/loop}-->
</ul>
<div style="float: left;">$multithreadlistpage</div>
<div style="clear: both;"></div>
```
