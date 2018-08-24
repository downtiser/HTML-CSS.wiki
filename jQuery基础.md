### JQuery是对DOM等的上层封装

#### 使用前先导入: `<script src="jquery-1.12.4.js"></script>`,在script中调用其下的方法:`jQuery.xxxx`或`$.xxxx`
* Jquery对象加[0]转换为DOM对象，`$(DOM对象)`转换为Jquery对象

#### jQuery选择器:
* **普通选择器**
* 选择指定id的标签:`$("#i1")`,返回一个列表，用[0]取出标签
* 选择指定class的标签：`$('.c1')`
* 选择标签：`$('div')`
* 选择所有:`*`
* 选择多种：`$(div, .c1, #i1)`
* **层级选择器**
* `$("#i1 div")`找到id为i1标签下的所有div标签
* `$('#i1>div')`只在i1的下一级标签中找指定标签
* `$('label+input')`匹配所有label后面紧跟的input标签
* `$('#i1~input')`匹配i1后面所有的input标签