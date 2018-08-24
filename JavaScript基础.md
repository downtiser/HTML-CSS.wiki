#### javascript是一门独立的语言，也需要有专门的解释器解释执行，浏览器本身就具有解释js的功能，js通常存在于HTML中，和css类似，撰写js代码要在HTML的header标签中通过加入`<script></script>`标签，然后在这个标签内写js代码块,这个标签内默认支持的js代码，如需更改为其它script语言，可以添加`type`属性.除此之外，还可以通过在script标签中添加属性`src="xxx.js"`导入js文件和其中的js代码，甚至可以导入远程的js文件. 但在header中添加script有风险，如果文件丢失或远程主机连接不上，会导致网页内容也无法显示，所以保险起见，应将script标签放在body标签的最后面.

#### js的几点注意
* js注释用`//`,多行注释用`/* */`
* 可以在浏览器审查中的控制台(console)中写js，可以直接看效果
* js每句结束后要加分号

#### js的基础:
* 变量:
    1. 全局变量：`name = 'downtiser'`,直接对变量值赋值即可
    2.局部变量： `var name = 'downtiser'`  在变量名前要加var,最好都这样用,避免定义函数内部变量时混乱
* 数据类型：
    1. 数字： `age = 20`
        * `age = '18'; parseINT(age)` 将一个字符串装换为数字
        * `age = '18'; parseFLOAT(age)`转为浮点数
    2. 字符串： `obj = "downtiser"`  
```
obj.length                           长度
obj.trim()                           移除空白
obj.trimLeft()
obj.trimRight)
obj.charAt(n)                        返回字符串中的第n个字符
obj.concat(value, ...)               拼接  和'+'作用相同
obj.indexOf(substring,start)         子序列位置
obj.lastIndexOf(substring,start)     反向找子序列位置
obj.substring(from, to)              根据索引获取子序列，找到to的前一个位置
obj.slice(start, end)                切片 到end前一个字符
obj.toLowerCase()                    大写
obj.toUpperCase()                    小写
obj.split(分隔符, 获取个数)           分割，返回一个数组
obj.search(regexp)                   从头开始匹配，返回匹配成功的第一个位置(g无效)
obj.match(regexp)                    全局搜索，如果正则中有g表示找到全部，否则只找到第一个。
obj.replace(regexp, replacement)     替换，正则中有g则替换所有，否则只替换第一个匹配项，
```
* 定时器: `setInterval("alert(123);", 5000)`，创建定时器，每隔指定 **毫秒** 数执行一次指定命令
* 定义函数：`function f1(){   }`通过function定义函数，类似于python的`def`，通过大括号限制函数体
* 在浏览器控制台输出指定内容:`console.log("hello!")`
* 获取指定id的标签:`document.getElementById("i1")`,`document`会遍历整个HTML文件
    * 获取标签中的文本: `tag = document.getElementById("i1");tag.innerText`>>>`Hello! World`
* 利用以上知识实现字符串滚动:  
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
    <script src="commons.js">

    </script>
</head>
<body>
    <div id="i1">Welcome! Downtiser!</div>

    <script>

        function f1() {
            var tag = document.getElementById("i1");
            var content = tag.innerText;
            var head_char = content.charAt(0);
            var length = content.length;
            var others = content.substring(1, length);
            var new_content = others + head_char;
            tag.innerText = new_content;
        }
        setInterval("f1()", 100);

    </script>
</body>
</html>
```
* 布尔类型：true,false,注意首字母要小写
* 数组(类似于列表)：`obj = [1, 2, 3]`  
```
obj.length          数组的大小
 
obj.push(ele)       尾部追加元素
obj.pop()           尾部获取一个元素
obj.unshift(ele)    头部插入元素
obj.shift()         头部移除元素
obj.splice(start, deleteCount, value, ...)  插入、删除或替换数组的元素
                    obj.splice(n,0,val) 指定位置插入元素
                    obj.splice(n,1,val) 指定位置替换元素
                    obj.splice(n,1)     指定位置删除元素
obj.slice(end,start )        切片
obj.reverse( )      反转
obj.join(分隔符)     指定分隔符将数组元素连接起来以构建一个字符串
obj.concat(val,..)  连接数组
obj.sort( )         对数组元素进行排序
```
* 字典:`d = {"name":downtiser, "age":18}`
    * 获取字典中的值：`d.name`或`d["name"]`
* for循环：js中有两种for循环
    1. `a = [1, 2, 3, 4]; for(var item in a){console.log(a[item]);}` 注意循环到的item是元素的索引，要获取元素，要再用`[]`提取值, 同理，循环字典时返回的也是key，而不是value
    2.`for(var i=1; i<=10; i++){}`类似于C的for循环
* 条件语句:
```javascript
if(条件){
}else if(条件){
}else{
}
```
* 比较判断:`1=="1"`返回true,表示值相等,`1==="1"`返回false,表示包括值和类型都相等,`1!="1" `返回false,表示值不相等，`1!=="1"`返回true，表示值和类型都不相等
* 关系：与:`&&`, 或:`||`
* 返回顶部：`document.documentElement.scrolltop=0`
* `break`:结束循环;`continue`直接开始下一次循环
* `while(){}`和python的while循环类似
* `switch(n){case 123:console.log(123);break; case 456:console.log(456);break;default:console.log("n");}`switch语句，和C的类似
* 定义函数:
    * `function f(arg){return arg;}`，普通函数
    * 匿名函数 `function(){}`只在定义函数时调用，可与setInterval搭配
    * 自执行函数 `(function(arg){console.log(arg)})(a)`函数定义完后直接执行并传入参数，使得无需调用该函数就可以执行函数，当导入js插件时其外部都会定义这么一个函数，避免多个插件的函数名重复导致混乱
* json序列化:
    * `JSON.stringify(list)`序列化
    * `JSON.parse(string)`反序列化
* 转义:将uri(url的父集)中的特殊字符，如中文进行转义
    * `encodeURI`
