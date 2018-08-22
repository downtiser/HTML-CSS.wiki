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
* 标签事件：
    1. `onclick("fun()")`为标签添onclick属性，并绑定操作，当鼠标点击标签时就会执行绑定的操作
用onclick配合js实现的模态框，并包含全选，取消，反选等功能:
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
    <style>
        .cover{
            position: fixed;
            top: 0;
            right: 0;
            bottom: 0;
            left: 0;
            background-color: #24292e;
            opacity: 0.5;
            z-index: 2;
        }
        .window{
            height: 350px;
            width: 500px;
            position: fixed;
            left: 50%;
            top: 50%;
            margin-left: -250px;
            margin-top: -200px;
            background-color: aliceblue;
            z-index: 3;
        }

        .hide{
        display: none;
        }
    </style>
</head>
<body style="margin: 0">
    <div> <!--底层-->
        <div>
            <input type="button" value="添加" onclick="show()">
            <input type="button" value="全选" onclick="ChooseAll()">
            <input type="button" value="取消" onclick="CancleAll()">
            <input type="button" value="反选" onclick="ReverseAll()">
        </div>
        <div>
            <table border="1">
                <thead>
                    <tr>
                        <th>
                            选择
                        </th>
                        <th>
                            主机IP地址
                        </th>
                        <th>
                            端口号
                        </th>
                    </tr>
                </thead>
                <tbody id="tb">
                    <tr>
                        <td>
                            <input type="checkbox">
                        </td>
                        <td>
                            192.168.10.10
                        </td>
                        <td>
                            6080
                        </td>
                    </tr>
                    <tr>
                        <td>
                            <input type="checkbox">
                        </td>
                        <td>
                            192.168.10.20
                        </td>
                        <td>
                            6080
                        </td>
                    </tr>
                </tbody>
            </table>
        </div>
    </div>
    <div id="cover1" class="cover hide">
        <!--遮罩层-->
    </div>
    <div id="win1" class="window hide">
        <!--模态框-->
        <div style="margin-top: 100px">
            <div style="width: 350px;margin: 0 auto">
                <div>
                    <input id="ip" type="text" style="display: block; margin: 15px auto" value="请输入主机IP地址" onclick="hide_ip()">
                </div>
                <div>
                    <input id="port" type="text" style="display: block; margin: 15px auto" value="请输入端口号" onclick="hide_port()">
                </div>
            </div>
            <div style="width: 160px; margin: 0 auto">
                <div style="float: right">
                    <input type="button" value="提交" onclick="hide()">
                </div>
                <div style="float: left">
                    <input type="button" value="取消" onclick="hide()">
                </div>
                <div style="clear: both"></div>
            </div>
        </div>
    </div>

    <script>
        function show() {
            document.getElementById("cover1").classList.remove("hide");
            document.getElementById("win1").classList.remove("hide");
        }
        function hide() {
            document.getElementById("cover1").classList.add("hide");
            document.getElementById("win1").classList.add("hide");
        }
        function hide_ip() {
            document.getElementById("ip").value = "";
        }
        function hide_port() {
            document.getElementById("port").value = "";
        }
        function ChooseAll() {
            var tb = document.getElementById("tb");
            var tr_list = tb.children;
            for(var i=0;i<tr_list.length;i++){
                var current_tr = tr_list[i];
                var checkbox = current_tr.children[0].children[0];
                checkbox.checked = true;
            }
        }

        function CancleAll() {
            var tb = document.getElementById("tb");
            var tr_list = tb.children;
            for(var i=0;i<tr_list.length;i++){
                var current_tr = tr_list[i];
                var checkbox = current_tr.children[0].children[0];
                checkbox.checked = false;
            }
        }

        function ReverseAll() {
            var tb = document.getElementById("tb");
            var tr_list = tb.children;
            for(var i=0;i<tr_list.length;i++){
                var current_tr = tr_list[i];
                var checkbox = current_tr.children[0].children[0];
                if(checkbox.checked) {
                    checkbox.checked = false;
                }else {
                    checkbox.checked = true
                }
            }
        }

    </script>
</body>
</html>
```