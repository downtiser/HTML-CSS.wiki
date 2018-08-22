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
* 标签事件：
    1. `onclick("fun()")`为标签添onclick属性，并绑定操作，当鼠标点击标签时就会执行绑定的操作