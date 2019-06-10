管理中心：界面-＞编辑器设置-＞Discuz! 代码
在PHP７环境里，使用MD５和RANDOM的标签不显示内容。其原因是PHP7里，函数preg_replace不支持带/e的修饰符。

１）添加文件 source/class/build/build_cache_bbcodes_callback.php
```php
<?php
if(!defined('IN_DISCUZ')) {
	exit('Access Denied');
}

class build_cache_bbcodes_callback {
    private $params;
    private $replacement;

    function __construct($params, $replacement) {
        $this->params = $params;
        $this->replacement = $replacement;
    }

    public function callback($matches) {
        switch($this->params) {
	    case 2:
    		$this->replacement = str_replace('{1}', $matches[2], $this->replacement);
		$this->replacement = str_replace('{2}', $matches[4], $this->replacement);
		break;
	    case 3:
		$this->replacement= str_replace('{1}', $matches[2], $this->replacement);
		$this->replacement= str_replace('{2}', $matches[5], $this->replacement);
		$this->replacement= str_replace('{3}', $matches[7], $this->replacement);
		break;
	    default:
		$this->replacement= str_replace('{1}', $matches[1], $this->replacement);
		break;
        }

        $this->replacement= str_replace('{MD5}', '_'.md5($matches[1]), $this->replacement);
        $this->replacement= preg_replace_callback('/{RANDOM}/', array($this, 'callback_random'), $this->replacement);
        return $this->replacement;
    }

    function callback_random($matches) {
        return '_'.random(6);
    }
}
?>
```

２）修改文件 source/function/cache/cache_bbcodes.php，将下面一段
```php
switch($bbcode['params']) {
	case 2:
		$bbcode['replacement'] = str_replace('{1}', '\\2', $bbcode['replacement']);
		$bbcode['replacement'] = str_replace('{2}', '\\4', $bbcode['replacement']);
		break;
	case 3:
		$bbcode['replacement'] = str_replace('{1}', '\\2', $bbcode['replacement']);
		$bbcode['replacement'] = str_replace('{2}', '\\5', $bbcode['replacement']);
		$bbcode['replacement'] = str_replace('{3}', '\\7', $bbcode['replacement']);
		break;
	default:
		$bbcode['replacement'] = str_replace('{1}', '\\1', $bbcode['replacement']);
		break;
}
if(preg_match("/\{(RANDOM|MD5)\}/", $bbcode['replacement'])) {
	$search = str_replace('is', 'ies', $search);
	$replace = '\''.str_replace('{RANDOM}', '_\'.random(6).\'', str_replace('{MD5}', '_\'.md5(\'\\1\').\'', $bbcode['replacement'])).'\'';
} else {
	$replace = $bbcode['replacement'];
}
```
改成
```php
$callback = new build_cache_bbcodes_callback($bbcode['params'], $bbcode['replacement']);
$replace = array($callback, 'callback');
```

３）修改文件 source/function/function_discuzcode.php，将下面一句
```php
$message = preg_replace($_G['cache']['bbcodes'][-$allowbbcode]['searcharray'], $_G['cache']['bbcodes'][-$allowbbcode]['replacearray'], $message);
```
改成
```php
foreach($_G['cache']['bbcodes'][-$allowbbcode]['searcharray'] as $key => $search){
    $replace = $_G['cache']['bbcodes'][-$allowbbcode]['replacearray'][$key];
    $message = preg_replace_callback($search, $replace, $message);
}
```