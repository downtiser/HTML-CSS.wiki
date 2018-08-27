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

#### Jquery中进行循环列表：`list.each(function(index){})`,使用.each时jQuery会自动循环列表中的每一个元素，并可绑定操作,用`this`代指循环到的元素，注意，如果要用jQuery中的方法，因为this是DOM对象，所以要先把this转为jQuery对象:`$(this)`,并且如果有形参的话会自动传入每个元素的索引值。对于列表中的每个元素如果想给它们添加属性，可以：`list.prop("name", "noob")`,jQuery会自动为每个元素添加指定属性,当不传第二个参数时，是获取标签的该属性的值
#### 三元运算:`var n = 条件? 真值: 假值` 如果条件为true,将第一个值赋给n，否则将第二个值赋给n
#### 绑定事件:`$('[type = "button"]').click(function(){})`jQUery会自动把列表中的每个元素都绑定上指定的事件,将click改为其他事件即可
#### 添加样式：`$('a').addClass('c1')`,移除样式：`$('a').removeClass('c1')`,注意返回值仍然是一个jQuery对象,还可以再继续筛选，进行链式编程
#### 筛选器:
* `$(this).next()`获取当前标签的下一个标签
* `.nextAll()`获取当前标签之后的所有标签
* `.nextUntil('#i3')`往后获取直到获取到某个标签
* `.prev()`获取上一个标签
* `.prevAll()`类似的
* `.prevUntil()`
* `.parent()`获取父标签
* `.parents()`获取其所有祖辈标签
* `.parentsUntil('#i1')`
* `.children()`获取子标签  
* `.siblings()`获取所有兄弟标签
* `.siblings.find('.c1')`找到每个兄弟标签的子标签中c1类的标签  
* `$(....).eq(1)`找到匹配到的标签列表中的指定索引的元素
* `.first()`找到匹配到的列表中的第一个元素
* `.last()`匹配到的最后一个元素
* `.hasClass('c1')`判断匹配到的元素是否包含指定类,有的话返回true，否则返回false
* 筛选器都可以传参数，例如`.children('#i1')`就会在当前标签的子标签中找到id为i1的标签
#### 获取标签中的内容
* `$(this).text()`获取匹配到的元素中的文本,可传参进行修改
* `$(this).html('<div></div>')`获取文本和内部标签，并可传参进行修改,会对文本进行html解析
* `$(..).val()`获取value属性的值，可传参进行修改
#### jQuery实现一键添加类删除类
* `$(...).toggleClass('hide')`如果匹配到的元素包含指定类，就将指定类移除，否则就添加指定类
#### 属性操作：
* **attr**:专门用于设置自定义属性
* `$(..).attr("type")`获取对象指定属性的值，`$(..).attr("name","downtiser")`给属性赋值
* `.removeAttr('name')`移除指定属性
* **prop**:专门用于checkbox,radio标签
* `$(..).prop('checked')`,`$(..).prop('checked','checked')`

#### 添加标签:
* `tag='<div></div>';$(..).append(tag)`，将新标签添加至匹配到的标签内部最后
* `.prepend(tag)`添加到内部最前面
* `.after(tag)`添加到当前标签后面
* `.before(tag)`添加到当前后面

#### 删除:
* `.empty()`清空标签中的内容 
* `.remove()`删除匹配到的标签，也可传参进行筛选
#### `.clone`复制匹配到的标签

#### css处理：用jQuery直接对css样式进行操作
* `$(..).css('color',' red')` 第一个参数传样式名，后一个传值
#### 位置
* **scroll**
* `$(window).scrollTop()` 获取当前窗口的滚轮，可赋值进行修改,将Top改为left可以对横向位置的滑轮进行修改
* `$(div).scrollTop`获取指定标签的滚轮
* **.offset()**:获取指定标签左上角在HTML中的坐标,(top, left)
* **.position()** 获取指定标签关于其relative父标签的坐标
* `$(..).height()`,获取标签实际高度(纯高度)
* `.innerHeight()`,获取padding+纯高度
* `.outerHeight()`,获取边框+纯高度+padding高度
* `.outerHeight(true)`,获取边框+纯高度+padding高度+距离窗口顶部高度
#### 绑定事件
* `$(..).click(function(){})`为匹配到的元素绑定指定事件，将click替换为其它事件,无法进行委托
* `$(..).bind('click',function(){})`第一个参数传事件，后面传操作，无法委托
* `$(..).unbind('click')`解除绑定,如果第二个参数传入函数，则会解除特定函数的绑定
* `$(..).delegate('a','click',function(){})` 第一个参数进行子标签筛选，第二个参数绑定事件，第三个传操作，能够委托
* `$(..).undelegate('a', 'click')`类似
* `$(..).on('click',function(){})`事件后可以传参进行筛选子标签,筛选后可以委托
* `$(..).off('click',function(){})`解绑
* 委托:当用`click`,`bind`进行绑定事件时，是在触发事件前就已经对现有标签进行绑定事件，而对于`delegate`,`on`来说，能够进行委托，即在触发该事件的同时为其绑定事件，所以委托绑定能够给新增标签也绑定事件
* 阻止后续事件发生:对于a标签来说，本身具有一个click事件，当我们再为它绑定事件时，新事件的优先级高于默认事件，如果想要只执行新事件，然后阻止后续事件的发生，在DOM中：`<a onclick:"return fun(); href="...."></a>`如果fun()返回false，就会阻止事件继续进行，在jQuery中：`$(..).click(function(){return false})`也可以阻止后续事件进行
* `$('function(){}')`当页面框架加载完成后自动执行该函数

#### jQuery扩展：为jQuery添加自定义方法:
* `$.extend({'noob':function(){...}})`,然后$.noob()调用该方法
* `$.fn.extend({'noob':function(){}})`$(..).noob()调用方法
* 自己写jQuery扩展时要注意用自执行函数包裹内容，避免变量冲突