#### DOM,将html转成可查找的文档
* 标签直接查找：
    1. `document.getElementById("i1")` 通过标签id找单个标签
    2. `document.getElementsByTagName('div')`通过标签类型找多个标签，组成一个列表
    3. `document.getElementsByClassName("c1")`通过标签类找多个标签，组成一个列表
    4. `documnet.getElementsByname("lol")`根据标签name属性找标签
* 标签间接查找:先直接查找标签，再找到与这个标签有相对关系的标签：
```
parentNode          // 父节点
childNodes          // 所有子节点
firstChild          // 第一个子节点
lastChild           // 最后一个子节点
nextSibling         // 下一个兄弟节点
previousSibling     // 上一个兄弟节点
 
parentElement           // 父节点标签元素
children                // 所有子标签
firstElementChild       // 第一个子标签元素
lastElementChild        // 最后一个子标签元素
nextElementtSibling     // 下一个兄弟标签元素
previousElementSibling  // 上一个兄弟标签元素
```
    
* 标签操作：
    1. `tag1.innerText`获取标签中的文本内容,可以进行赋值更改，可结合标签查找和for循环进行批量修改
    2. `tag1.className`获取标签的类属性值，并可赋值修改
    3. `tag1.classList`获取标签的多个类属性值，组成一个列表返回，可通过`.add()`,`.remove()`方法添加移除
    4. `checkbox.ckecked = true`获取checkbox标签内的选择情况，赋值为true则会勾选，false则会取消选择
    5. `tag.innerHTML` 找到标签内的全部内容，包括标签,也可以往其中重新赋值加入新标签
    6. `tag.value` 获取标签内value属性的值，并可重新赋值，主要用于input标签和select标签
    7. `tag.selectedIndex`获取select标签选项的索引，并可重新赋值
    8. `tag.style`获取标签样式， `tag.style.fontSize = "15px"`获取具体样式并做修改
    9. `tag.setAttribute("id","i1")`设置标签属性
    10. `tag.removeAttribute("id") `移除属性
    11. `tag.attributes`获取所有属性
    12. `tag.submit()`使表签能够提交表单
* 创建标签并添加到html中:
    1. `var tag = "<input type="text" />";parentTag.insertAdjacentHTML('beforeEnd',tag)`创建一个标签，并将其插入到其父标签内部的最后,第一个参数只能是'beforeBegin'、 'afterBegin'、 'beforeEnd'、 'afterEnd'
        * `beforeBegin`,在指定标签外部前一个位置插入
        * `afterBegin`,在指定标签内部第一个位置插入
        * `beforeEnd`在内部最后一个位置插入
        * `afterEnd`在外部后一个位置插入
    2. `var tag = document.createElement("input");parentTag.appendChild(tag)`创建一个标签对象
* `alert(123)`弹出警告框
* `confirm("Right?")`弹出确认框，当点击确认时返回true,点击取消时返回false
* `location.href`获取当前页面url，也可以进行赋值修改进行跳转
* `location.reload()`刷新页面
* `obj = setInterval("f()",5000)`实例化定时器
* `clearInterval(obj)`清除定时器实例
* `setTimeOut("f()",5000)`，在指定时间后执行绑定操作，只执行一次
* `clearTimeOut()`删除等待器
* 标签事件：
    1. `onclick="fun();"`为标签添onclick属性，并绑定操作，当鼠标点击标签时就会执行绑定的操作
    2. `onfocus="fun();"`当标签获取焦点时执行绑定的操作
    3. `onblur="fun();"`当标签失去焦点时执行绑定的操作,可配合onfocus实现光标未进入input时有默认内容，进入时出现默认内容. PS:也可以直接在input框内添加属性`placeholder = "内容"`实现
    4. `onmouseover="f();"`当鼠标移动到指定标签处时执行绑定命令
    5. `onmouseout="f();"`当鼠标移出指定标签时执行
* 事件总表：  
![event](https://github.com/downtiser/HTML-CSS/blob/master/event.png)
* js事件，行为，结构相分离:用js实现hover的功能,用了绑定事件的另一种方式，先获取dom对象，然后用`obj.事件名=...`进行绑定
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
    <style>
        .table{
            height: 300px;
            width: 600px;
        }
    </style>
</head>
<body>
    <table class="table">
        <tr><td>1</td><td>2</td><td>3</td></tr>
        <tr><td>1</td><td>2</td><td>3</td></tr>
        <tr><td>1</td><td>2</td><td>3</td></tr>
    </table>


    <script>
        document.getElementsByTagName("table")[0].border = "1"
        var myTrList = document.getElementsByTagName("tr");
        var len = myTrList.length;
        for (var i=0; i<len; i++){
            myTrList[i].onmouseover = function () {
                this.style.backgroundColor = "red";  //哪个标签调用该函数，this就指谁,这里只能用this,用myTrList[i]不会起作用,因为在真正调用函数时，i 已经不存在了
            }

            myTrList[i].onmouseout = function () {
                this.style.backgroundColor = "";
            }

        }
    </script>
</body>
</html>
```
* 当用第一种方法绑定事件时，如果要使用this，必须在标签中调用函数时就将this作为参数传入:`<div onclick="f(this);></div>"`，否则在函数中调用的this是全局对象window,在函数中调用对应的位置参数就是对象本身：`function f(t){}`，那么t就是对象

* 第三种绑定事件方法：当需要为某个标签的某个事件添加内容时，可以使用：`tag.addEventListener("click",funnction(){};false)`,其中第一个参数为事件名，第二个参数为要添加的内容，第三个参数若为false，表示冒泡方式时间捕捉，即若有一个父标签和一个子标签，都这样绑定了click事件，那么鼠标点击子标签时，会先触发子标签的事件，再触发父标签的事件，如果为true，则为捕捉式触发事件，即触发时先触发父标签的事件，再触发子标签的事件. 其中body标签为最外部的父标签


  

