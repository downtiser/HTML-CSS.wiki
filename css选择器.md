### css能为标签添加各种各样的外观，板式等属性，给标签做装饰 注：css中注释用`/*...*/`
* 在标签上设置style属性：如`style=background-color=black;height=40px;width=80px`style中可以添加多个属性,为key-value格式，每个属性间用分号间隔
* 编写样式：
1. 第一种方法:直接在标签的style属性中添加相关属性
2. 第二种方法：在HTML文件的head标签中添加`<style></style>`标签,通过css选择器实现
* id选择器：在其中如下添加`#i1{background-color: gray;height: 40px;}`就可以使id为i1的标签变为指定样式,并不常用
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
    <style>
        #i1{
            background-color: gray;
            height: 40px;
            width: 1000px;
        }
    </style>
</head>
<body>
    <div id="i1">Downtiser</div>
    <!--可以style里设置background_color可以指定背景色，可以输入颜色名或rgb颜色编码-->
    <div style="background-color: #aba8a5">Noob</div>
    <div></div>
</body>
</html>
```
* class选择器: 为想设置相同样式的标签添加属性`class`并赋上同一个值，在`<style></style>`中以`.class1{background-color: gray;height: 40px;}`就可以为属于同一个`class` class1 的标签设置相同样式,这个最常用
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
    <style>
        .c1{
            background-color: #aba8a5;
            height: 40px;
        }
    </style>
</head>
<body>
    <div class="c1">Downtiser</div>
    <span class="c1">Noob</span>
    <div class="c1">idiot</div>
</body>
</html>
```
* 标签选择器，为某一个标签设置样式，在同一个文本里所有该标签都会用该样式
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
    <style>
        /*.c1{*/
            /*background-color: #aba8a5;*/
            /*height: 40px;*/
        /*}*/
        div{
            background-color: dimgrey;
            color: midnightblue;
        }
    </style>
</head>
<body>
    <div class="c1">Downtiser</div>
    <span class="c1">
        <div>Noob</div>
    </span>
    <div class="c1">idiot</div>
</body>
</html>
```
* 层级选择器：可以令符合某一层级关系的标签为指定样式，如指定所有`span`下的`div`标签为指定样式,或者属于某一个类的标签下的标签,如`.c1 .c2 input{color=red}`会去找到class为c1标签下的class为c2的标签下的input标签引用指定样式，层之间用空格分隔
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
    <style>
        /*.c1{*/
            /*background-color: #aba8a5;*/
            /*height: 40px;*/
        /*}*/
        span div{
            background-color: dimgrey;
            color: midnightblue;
        }
        .c1 div{ /*也可以选择某一个类下的某个标签*/
            background-color: dimgrey;
            color: midnightblue;
        }
    </style>
</head>
<body>
    <div class="c1">Downtiser</div>
    <span class="c1">
        <div>Noob</div>
    </span>
    <div class="c1">idiot</div>
</body>
</html>
```
* 组合选择器,为一批id或类同时指定样式,之间用逗号分隔:`#i1,#i2,#i3{color=red}`,`.c1,.c2{color=red}`
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
    <style>
        /*.c1{*/
            /*background-color: #aba8a5;*/
            /*height: 40px;*/
        /*}*/
        #i1,#i2{
            color: midnightblue;
        }
        .c1,.c2{
            background-color: dimgrey;
        }
    </style>
</head>
<body>
    <div class="c1">Downtiser</div>
    <span class="c1">
        <div id="i1">Noob</div>
    </span>
    <div class="c2">idiot</div>
    <div id="i2">idiot</div>
</body>
</html>
```
* 属性选择器:将符合指定属性的标签指定样式:`input[type="text"]{height=40px}`指定所有类型为text的输入框的高度为40像素.也可以指定自定义属性,`.c1[lol="noob"]{height=40px}`
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
    <style>
        /*.c1{*/
            /*background-color: #aba8a5;*/
            /*height: 40px;*/
        /*}*/
        #i1,#i2{
            color: midnightblue;
        }
        .c1,.c2{
            background-color: dimgrey;
        }
        input[type='text']{height: 30px}
    </style>
</head>
<body>
    <div class="c1">Downtiser</div>
    <span class="c1">
        <div id="i1">Noob</div>
    </span>
    <div class="c2">idiot</div>
    <div id="i2">idiot</div>
    <input type="text" name="user">
    <input type="password" name="password">
</body>
</html>
```
* 样式优先级:如果对一个标签的某一个样式属性，如color，多次设定了样式，那么优先级顺序为，标签内部的style属性规定的最高，在选择器中定义的属性越先规定，优先级越低,可以在浏览器中审查中的style查看优先级

* 从css文件中导入样式：如果要为多个html文件添加相同样式，可以创建一个css文件，里面添加指定样式，让后在要应用样式的html文件中通过`<link rel="stylesheet" href="xxxx.css" />`来将指定样式导入：  
* css文件：
```css
.c1{background-color: dimgrey;
    color: black;
}

.c2{background-color: blueviolet}

input[type='text']{height: 30px}
```
* html文件：
````html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
    <style></style>
    <link rel="stylesheet" href="common.css" />
    <!--从指定css文件中导入样式-->
</head>
<body>
    <div class="c1">Downtiser</div>
    <span class="c1">
        <div id="i1">Noob</div>
    </span>
    <div class="c2">idiot</div>
    <div id="i2">idiot</div>
    <input type="text" name="user">
    <input type="password" name="password">
</body>
</html>
```
#### 几种样式:
* 边框:为内容添加边框`<div style="border: 2px solid red">Downtiser</div>"`设置边框，宽度为2像素，类型为实线，颜色为red
    * 线条类型还有：dotted点虚线 double双层边框
    * `border`改为
        * `border-left`只在左边加边框
        * `border-right`只在右边加边框
        * `border-buttom`只在底部加边框
        * `border-top`只在顶部加边框
* height:设置标签高度, `height=40px`
* width:设置标签宽度,`witdth=100px` `px`设置单位为像素，`80%`可以设置占页面宽度的80%，注意height不能这样设置，因为高度无穷尽
* font-size:设置字体大小,`font-size=25px`
* text-align:设置内容位置,`text-align=center`使内容水平居中
* line-height:使内容垂直居中,要将值设为这个标签的高度:`line-height=40px`
* font-weight:设置字体粗细，可以自己指定粗细`font-weight=600`,也可以默认`font-weight=bold`
* color:设置字体颜色
* **float**:因为div是块级标签，如果想将两个div，一个宽度为70%，另一个为30%，堆叠在同一行，就需要添加`float`属性,`float=left`表示向左堆叠,如果几个堆叠的div宽度超过100%，超出的div就会自动换行. 当使用float时，为避免子标签失去父标签的控制，需要在内部最后加上`<div style="clear: both"></div>`
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
</head>
<body>
    <div style="width: 30%;background-color: rebeccapurple;float: left">lol</div>
    <div style="width: 70%;background-color: dimgrey;float: left">lol</div>
</body>
</html>
```
* **display**:将块级标签转换为行内标签:`display=inline`,将行内标签转换为块级标签:`display=block`
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
</head>
<body>
    <div style="display: inline;background-color: blueviolet">dodo</div>
    <span style="background-color: blue;display: block">skdoskd</span>
</body>
</html>
```
* 内联标签无法设置高度，宽度，padding，边距等,块级标签可以,所以希望一个标签既具有行内标签属性，又有块级标签属性，需要用`deiplay=inline-block`,使标签既具有inline特性：默认自己有多少占多少，又具有block特性：可以设置高度，宽度，padding，边距等特性
* `display=none`:让标签消失,可以实现用户触发时出现，未触发时不可见
* margin:外边距，通过为子div标签设置如`margin-top:10px`可以让子标签不再和父标签顶部贴合，而是会留出指定边距，但子标签本身高度并没有变化,而是其位置发生变化，类似的还有`margin-buttom`,`margin-left`,`margin-right`. 主要应用于使div标签居中:`margin: 0 auto`,意义就是使该标签上下间距为0，左右自动居中
* padding:内边距，通过为div标签设置`padding-top:10px`,可以让标签本身尺寸发生变化，相当于往标签上部填充标签，里面的文字等会向下移动，效果是区块位置没变，而往下延伸，`padding-buttom:`则是在标签底部接上指定尺寸的标签，标签内的内容不会移动，标签效果和top一样，只是内容移动不同