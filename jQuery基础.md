### JQuery是对DOM等的上层封装

#### 使用前先导入: `<script src="jquery-1.12.4.js"></script>`,在script中调用其下的方法:`jQuery.xxxx`或`$.xxxx`
* Jquery对象加[0]转换为DOM对象，`$(DOM对象)`转换为Jquery对象

#### jQuery选择器:[文档](http://jquery.cuishifeng.cn/)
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
* **基本选择器**
* `$('a:first')`获取匹配到的第一个元素
* `$('a:last')`获取匹配到的最后一个元素
* `$(`a:eq(0)`)`获取匹配到的元素列表中指定索引的元素，索引从0开始
* **属性选择器**
* `$('[name]')`选择所有具有某种属性的标签
* `$('[name="downtiser"]')`选择属性为指定值的标签
* **表单**
* `$(':text')`找到所有类型为text的input标签,将text改为radio,button,submit等可以查找其他类型的input标签
* 给input标签添加属性`disabled`可以使得input标签无法编辑，可以用`$(":disabled")`找到所有不可编辑的标签，改为enabled可以找可编辑的标签
* `$(":selected")`找到所有select标签中选中的选项
* `$(':checked')`找到所有复选框中被选中的选项

#### Jquery中进行循环列表：`list.each(function(index){})`,使用.each时jQuery会自动循环列表中的每一个元素，并可绑定操作,用`this`代指循环到的元素,并且如果有形参的话会自动传入每个元素的索引值。对于列表中的每个元素如果想给它们添加属性，可以：`list.prop("name", "noob")`,jQu条件ery会自动为每个元素添加指定属性,当不传第二个参数时，是获取标签的该属性的值
#### 三元运算:`var n = 条件? 真值: 假值` 如果条件为true,将第一个值赋给n，否则将第二个值赋给n