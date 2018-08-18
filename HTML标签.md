#### 网页的实现本质上是建立了一个socket，服务端将网页的HTML文本以字符串的格式发送给客户端，客户端通过浏览器解析符合某种格式的字符串，然后将网页实际内容呈现出来。
#### 一个简单的例子:  
```python
#Downtiser
import socket

def handle_request(client):
    msg = client.recv(1024)
    print(msg.decode())
    client.send('HTTP/1.1 200 OK\r\n\r\n'.encode())
    client.send("<h1 style='background-color:blue;'>Hello! How are you.</h1>".encode())
    #通过发送特定格式的字符串，使得文本实际内容能够以某种格式表达出来

def start_server():
    server = socket.socket()
    server.bind(('localhost', 6080))
    server.listen(5)
    while True:
        print('Waiting for client...')
        conn, addr = server.accept()
        print('Client is on!')
        handle_request(conn)
        conn.close()

if __name__ == '__main__':
    start_server()
```  
用浏览器访问6080端口(localhost:6080)，就能看到大字体红色背景的文本内容

### HTML是一种浏览器能够识别的规则:
* 标签：类似于：`<a href="http://www.baidu.com">` 这样的叫标签，其中类似于`href=...`这样的叫属性
    * 标签存在的意义：便于未来查找相关内容，便于以后使用css和js进行操作
    * 自闭合标签：`<meta charset="UTF-8">`，不需要在末尾加上`</..>`这样的闭合标签,这种标签数量很少,在本标签里末尾可加/，也可不加，建议加上，便于区分
    * 主动闭合标签：`<title>Downtiser</title>`，需要手动添加闭合标签，在pycharm中这种标签在写完起始标签后pycharm会自动补上闭合标签
* `<head></head>`标签规定了文本的一些属性，主要有下面几个子标签:
    * `<meta />`标签：配置字符编码，刷新，跳转，关键字，描述，兼容IE等属性.
* `<body></body>`标签:包含网页主要内容 标签可以互相嵌套
    * 特殊字符：`&nbsp; &gt; &lt`分别表示空格，大于号，小于号，类似的有很多
    * 块级标签：每一次调用标签，标签里的内容都会占用新一行
        * `<p></p>`：生成一个指定内容的段落，段落与段落直接会留一空白行
            * `<br />`: 用于在段落内部换行
        * `<h1></h1>`:用于生成不同大小的加大加粗标题，大小从`<h1>`到`<h6>`递减
        * `<div></div>`:白板，只会换行，但适合用css进行渲染
    * 行内标签(内联标签):连续调用，标签内容都会在原来那行输出
        * `<span></span>`:白板，本身不带任何特性，用于使用css进行渲染
    * 在浏览器如chrome中可以右键审查,然后选择最左上角的选择元素,就可以用鼠标查看网页内容的标签,点击具体内容，就可以查看这个内容的样式等属性
    * `<input />`：输入标签
        * `<input type="text" />` type属性指定输入框类型，除text外还有date日期，button按钮，password密码等很多类型