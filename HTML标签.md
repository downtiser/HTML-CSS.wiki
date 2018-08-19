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
```html
<!DOCTYPE html>  <!--指明文件类型，让浏览器知道以什么标准去解释html文件,html为通用的标准 -->
<html lang="en">  <!--在一个html文件中，html标签只能有一个代表实际内容由此开始-->
<head>
    <!--head 标签也只能有一个 在head标签中，规定了body中内容的一些基本属性，
    同时这些标签对外部不可见-->
    <meta charset="UTF-8">  <!--标签内可以写属性 如charset="utf-8"规定字符编码集，避免乱码-->
    <!--<meta http-equiv="Refresh" content="3">指定页面操作，http-equiv指定操作为Refresh刷新，content指定操作内容，3指定了刷新时间间隔-->
    <!--<meta http-equiv="Refresh" content="3;Url=http://www.baidu.com">-->
    <!--指定3秒后跳转到指定url-->
    <meta name="keywords" content="downtiser,noob">
    <!--指定网站关键字，当用搜索引擎搜索这些关键字时，会返回这个网页-->
    <meta name="description" content="downtiser's web">
    <!--添加网站的描述信息-->
    <meta http-equiv="x-ua-compatible" content="IE=EmulateIE7">
    <!--是文本兼容IE浏览器，指定IE浏览器以新规范解析文本-->
    <link rel="shortcut icon" href="images/my_icon.jpg">
    <!--为浏览器小标签添加小图标-->
    <title>Downtiser</title>  <!--指定了浏览器最上方的标签格的名称，不会显示在实际1内容中-->
</head>
<body>          <!--body标签只能有一个 -->
<a href="http://www.baidu.com">百度</a>
<p>hello! world!<br>You are noob!</p>
<p>lol</p>
</body>
</html>
```  
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <title>Downtiser is a noob</title>
</head>
<body>
    <a href="http://www.baidu.com">idiot&nbsp;&nbsp;&nbsp;&GT;noob</a>
    <!--&nbsp;代表一个空格 &GT代表大于号, 类似这样格式用来表示特殊字符-->
    <a href="http://www.baidu.com">百度</a>
    <p>hello! world!<br />You are noob!</p>
    <p>lol</p>
    <h1>Downtiser</h1>
    <h2>NOOB</h2>
    <h4>idiot</h4>
    <h6>lupus</h6>
    <span>lol</span>
    <span>lol</span>
    <span>lol</span>
    <span>lol</span>
</body>
</html>
```  
* `<input />`：输入标签，也属于行内标签
    * `<input type="text" />` type属性指定输入框类型，除text外还有date日期，button按钮，password密码, submit提交等很多类型
        * `<input type='button' value='log in' /> ` 通过设置value可以指定输入框默认内容
    * 如果要获取输入框内容，需要用`<form></form>`将输入输入标签包裹起来，生成一个表单，当抓取到提交操作后，就获取输入的内容并返回至指定位置
    * 为了让服务端能够区分不同输入框中的内容，需要给每个`input`添加属性`name`用以标记，当点击提交按钮后，这些输入框中的数据就会被打包成一个字典发送到指定地点，key就是name的值
* 客户端web
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>log in</title>
</head>
<body>
    <form action="http://localhost:6080/index" method="get">  <!--生成表单 action指定点击提交按钮后将表单发往何处-->
        <!--method指定表单提交方式，get会将数据内容拼接在URL中发送给服务端，所以提交后在地址末尾能看到提交的信息-->
        <div>User Name:</div>
        <input type="text" name="user" title="input your user name"/>
        <!--不同类型的输入框-->
        <div>Password:</div>
        <input type="password" name="password" title="input your password"/>
        <div>Email:</div>
        <input type="email" name="email" title="input your email" />
        <!--name用于标记该输入框，便于提交表单后服务端查找数据，title中的内容会在鼠标移至输入框时弹出一个小标签显示该内容-->
        <br />
        <input type="button" value="Log in" /> <!--button就是一个白板按钮-->
        <input type="submit" value="Real Log in" />
        <!--提交表单按钮, 点击后提交表单-->
    </form>
    <br />
    <form action="http://localhost:6080/index" method="post">
        <!--post方式将数据放在请求体中发送给服务端，在地址栏里看不见内容-->
        <div>User Name:</div>
        <input type="text" name="user" title="input your user name" />
        <div>Password:</div>
        <input type="password" name="password" title="input your password" />
        <div>Email:</div>
        <input type="email" name="email" title="input your email" />
        <br />
        <input type="button" value="Log in" />
        <input type="submit" value="Real Log in" />
    </form>
</body>
</html>
```  
* 服务端用python的`tornado`web框架处理提交的表单  
```python
#Downtiser
import tornado.ioloop #tornado 是一个web框架
import tornado.web

class MainHandler(tornado.web.RequestHandler):
    def get(self): #当服务端以get方式提交表单时调用该方法
        print('get')
        user = self.get_argument('user')  #获取用户登录输入的信息字典中的指定value
        password = self.get_argument('password')
        email = self.get_argument('email')
        if user == 'downtiser' and password == 'gu996080' and email == 'downtiser@gmail.com':
            self.write('Welcome Downtiser!')
        else:
            self.write('Invalid log in!')
    def post(self, *args, **kwargs): #以post方式提交表单时调用该方法
        print('post')
        user = self.get_argument('user')  # 获取用户登录输入的信息字典中的指定value
        password = self.get_argument('password')
        email = self.get_argument('email')
        if user == 'downtiser' and password == 'gu996080' and email == 'downtiser@gmail.com':
            self.write('Welcome Downtiser!')
        else:
            self.write('Invalid log in!')

application = tornado.web.Application([
    ("/index", MainHandler),  #当检测到用户输入/index是就调用指定类中的get方法
])

if __name__ == "__main__":
    application.listen(6080) #监听指定端口
    tornado.ioloop.IOLoop.instance().start()
```
* input标签的几种类型：注：通过添加value属性可以指定输入默认内容
    * `text`类型，普通输入文本
    * `password`,输入内容会以圆点形式展现
    * `button` 白板按钮
    * `submit`提交按钮，点击该按钮会提交表单 以上几种input实例可以参照上面代码
    * `radio`，建立单选框，如果多个单选框name相同，那么只能选择其中一个选项
    * `checkbox`,建立复选框，通过为多个复选框设置相同的name，在提交时会将同一name选中选框的value全部提交，在服务端可以用`self.get_arguments(name)`将全部value组成一个列表返回
    * `file`:实现上传文件，点击后会弹出选择文件的窗口, 要真正实现上传文件，需要依赖`<form>`的一个属性`enctype="multipart/form-data"`,该属性表示将本地文件一点一点发送给服务端
    * `reset`:将用户表单中的输入还原到初始状态，即用户输入会清空，但默认的内容不会清空
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
</head>
<body>
    <form enctype="multipart/form-data">
        <div>
            <div>请选择您的性别</div>
            Male:<input type="radio" name="gender" value="Male" checked="checked" /> <!--checked 指明该选框默认被选上-->
            <!--radio 设置输入内容为点选 为多个radio设置相同的name，那么只能选择其中的一个-->
            Female:<input type="radio" name="gender" value="Female" />
            <!--value用于让服务后台获取用户点选选项的内容-->
            Others:<input type="radio" name="gender" value="Others" />
        </div>
        <div>
            <div>请选择您的爱好:</div>
            看书:<input type="checkbox" name="hobby" value="1" checked="checked"/>
            写代码:<input type="checkbox" name="hobby" value="2" />
            玩游戏:<input type="checkbox" name="hobby" value="3" />
            游泳:<input type="checkbox" name="hobby" value="4" />
            <div>请选择您的技能</div>
            python：<input type="checkbox" name="lang" value="1" />
            c：<input type="checkbox" name="lang" value="2" />
            c++：<input type="checkbox" name="lang" value="3" />
            c#：<input type="checkbox" name="lang" value="4" />
            <div>请选择您要上传的文件:</div>
            <input type="file" name="userfile" />
        </div>
        <input type="submit" value="Submit" />
        <!--在嵌套标签中提交只会提交input里的内容-->
        <input type="reset" value="重置">
        <!--reset按钮会清空表单中用户所有的输入-->
    </form>
</body>
</html>
```
* 使用`<textarea name="name">默认值</textarea>`输入多行文本
* 设置下拉框 select也是行内标签
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
</head>
<body>
    <form>
        <div>
            <div>请输入:</div>
            <textarea name="texts">请输入内容</textarea>
            <div>请选择:</div>
            <select name="province">
                <option value="1" selected="selected">浙江省</option>
                <option value="2">河南省</option>
                <option value="3">河北省</option>
            </select>
            <div>请选择省份:</div>
            <select name="province2" multiple="multiple" size="4"> <!--multiple设置可多选，size设置页面显示条数 web上用crtl多选-->
                <option value="1" selected="selected">浙江省</option> <!--selected 设置默认选择值-->
                <option value="2">河南省</option>
                <option value="3">河北省</option>
            </select>
            <div>请选择</div>
            <select name="province3">
                <optgroup label="浙江省"> <!--为标签分组-->
                    <option value="1">杭州市</option>
                    <option value="2">温州市</option>
                </optgroup>
                <optgroup label="江苏省">
                    <option value="3">苏州市</option>
                    <option value="4">徐州市</option>
                </optgroup>
            </select>
        </div>
        <input type="submit" value="Submit" />
        <input type="reset" value="重置">
    </form>
</body>
</html>
```  
**总的来说，要将数据提交到后台，主要靠以上几种标签，规则是要设置name和value以使后台能够获取数据**
* `<a></a>`标签：
    * 实现超链接和跳转
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
</head>
<body>
    <a href="http://www.baidu.com">百度</a>
    <a href="http://www.google.cn" target="_blank">google</a>
    <!--target设置为_blank则会将链接在新的标签页中打开-->
</body>
</html>
```
* 设置锚点：点击该标签，就会跳转到本网页的指定位置
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
</head>
<body>
    <a href="#i3">第一章</a>  <!--通过标签id做锚点 要在id前加#号-->
    <a href="#i2">第二章</a>
    <a href="#i3">第三章</a>
    <div id="i1" style="height: 600px;">这是第一章</div>
    <div id="i2" style="height: 600px;">这是第二章</div>
    <div id="i3" style="height: 600px;">这是第三章</div> <!--通过为标签设置id，id要唯一，使得a标签做锚点可以和该标签绑定-->
</body>
</html>
```
* `<img src"" />`标签：用于在网页中插入图片，`src`属性指定图片源，`style`属性中可以用`height`，`width`等属性设置图片大小格式,通过将此标签嵌套在a标签中还可以用图片做超链接  
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
</head>
<body>
    <a href="http://www.baidu.com">
        <img src="images/pic2.jpg" style="height: 200px;width: 400px" alt="a image" title="image"/>
        <!--alt用于在图片失效时显示内容-->
    </a>
</body>
</html>
```  
* 列表：
    * 将`<li></li>`标签嵌套在`<ul></ul>`标签中形成列表,ul标签下再插入ul标签可以做多级列表
    * 将ul替换为ol可以使列表前每列前的圆点变为数字.
    * 将ul替换为dl,生成分层列表,可以在其中插入`<dt></dt>`指定每层的标题`<dd></dd>`指定每级的内容
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
</head>
<body>
    <ul>
        <li>搜索引擎:
            <ul>  <!--普通列表，以圆点开头-->
                <li>
                    <a href="http://www.baidu.com">百度</a>
                </li>
                <li>
                    <a href="http://www.google.com">google</a>
                </li>
            </ul>
        </li>
        <li>省份:
            <ol>  <!--数字列表，以数字开头-->
                <li>浙江省</li>
                <li>河北省</li>
                <li>广东省</li>
            </ol>
        </li>
        <li>分层列表
            <dl>
                <dt>t1</dt>
                <dd>d1</dd>
                <dd>d2</dd>
                <dd>d3</dd>
                <dt>t2</dt>
                <dd>d1</dd>
                <dd>d2</dd>
                <dd>d3</dd>
            </dl>
        </li>
    </ul>
</body>
</html>
```
* `<table></table>`表格,嵌套`<thead></thead>`设置表头,`<tbody></tbody>`嵌套表格主要内容',<tr></tr>'生成新的一行,`<th></th>`生成表头的列，`<td></td>`生成表体的列：通过给每列添加`colspan`和`rowspan`属性可以实现合并单元格的效果
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
</head>
<body>
<table border="1"> <!--border设置边框-->
    <thead> <!--生成表头-->
        <tr>
            <!--tr生成新的一行-->
            <th>姓名</th> <!--th为表头的列-->
            <th>学号</th>
            <th>操作</th>
        </tr>
    </thead>
    <tbody>
    <!--添加表格内容-->
        <tr>
            <td rowspan="2">downtiser</td> <!--td为每行的列 rowspan指定该单元格占两行-->
            <td>3170103452</td>
            <td>
                <a href="http://www.baidu.com" target="_blank">搜索</a>
                <a href="image.html" target="_blank">图片</a>
            </td>
        </tr>
        <tr>
            <td colspan="2">317010333</td>
            <!--colspan指定该单元格占两列-->
        </tr>
    </tbody>
</table>
</body>
</html>
```
* `<label for""></label>`：label通常和input联合使用，通过为label添加for属性关联输入框的id，使得两者建立关联，当点击lable中的文字时时会自动跳转到关联的input中
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
</head>
<body>
    <label for="username">用户名:</label>
    <input id="username" type="text">
</body>
</html>
```
* `<field></field>` 配合`<legend></legend>`标签实现为指定内容添加边框的效果,示例如下:
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
</head>
<body>
    <fieldset>
        <legend>Log in</legend>
        <label for="username">用户名:</label>
        <input id="username" name="user" type="text">
        <br />
        <label for="password">密码:</label>
        <input id="password" name="password" type="password">
    </fieldset>
</body>
</html>
```  
结果:![结果](https://github.com/downtiser/HTML-CSS/blob/master/http_pic2.jpg)


