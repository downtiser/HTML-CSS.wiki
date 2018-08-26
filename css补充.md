#### position: 让某个标签始终固定在浏览器窗口的某个位置:
* `position=fixed`将标签进行分层，使得指定标签能够飘在其他标签上方，并固定在指定位置，`bottom=20px; right=20px`将标签固定在窗口右下角指定位置，注意设置fixed后块级标签将不再占一整行，如果要达到占一整行的效果,可以`left=0;right=0`，当设计漂浮网页头时，为避免网页头遮挡内容，可以将主要内容标签设置`margin-top`使得二者分离
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
</head>
<body style="margin: 0 auto">
    <div style="height: 40px;background-color: blueviolet;position: fixed;right: 0;left: 0;top: 0">
        header
    </div>
    <div style="height: 6000px;background-color: lightgrey;margin-top: 40px">
        body 
    </div>
</body>
</html>
```
* `position=absulute`，同样也可以指定位置放置，但一开始出现在什么位置，以后就固定在什么位置，不会随页面滚动而自动调整位置，需要和position的另一个属性relative配合使用.通过给父标签添加`position=relative`属性，然后在子标签中添加`position=absolute`属性，就可以指定子标签出现在相对于父标签的固定位置
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
</head>
<body>
<div style="height: 200px;width: 400px;margin: 0 auto;position: relative;border: 1px solid red">
    <div style="height: 40px;width: 40px;background-color: #24292e;position: absolute;right: 0;bottom: 0"></div>
</div>
</body>
</html>
```
* 利用position可以做遮罩，使某一层完全覆盖其它层，然后设置透明度`opacity=0.5`就可以起到透明遮罩的效果,添加属性：`z-index`可以指定标签的层号，数字越大，该标签就处在越上面,通过设置dispaly=none和js,可以起到用户一点击某个按钮就跳出弹窗的效果
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
</head>
<body>
    <div style="display: none;z-index: 3;position: fixed;height: 200px;width: 200px;top: 50%;left: 50%;margin-left: -100px;margin-top: -100px;background-color: red;
    ;"></div>
    <!--是标签居中-->
    <div style="display: none;z-index: 2;position: fixed;top: 0;left: 0;bottom: 0;right: 0;background-color: dimgrey;opacity: 0.5"></div>
    <div style="height: 5000px;background-color: blueviolet">sadhhakSHDSk</div>
</body>
</html>
```

#### overflow:当某个div内的图片大小超过div的大小时，图片会超过div的范围，为避免混乱，需要为外部标签设置`overflow`属性:
* `overflow=hidden`：将超出部分隐藏
* `overflow=auto`:超出部分不隐藏，但会出现滚动条，通过操作滚动条来浏览整张图片

#### hover:通过为某个类设置hover，实现当鼠标移动到标签上时应用某种样式(类似于鼠标移动到标签上时会变色):`.c1{background-color=red;} .c1:hover:{background-color=black}`就可以实现对属于c1的标签当鼠标未移动至标签时背景色为红色，移动至时变为黑色

#### `background-image: url("../image/pic1.jpg")`:为某个标签插入背景图片,如果标签大小超过图片大小，图片会自动堆叠，如果不想这种效果，可以设置`backround-repeat: norepeat;`，或者`backround-repeat: repeat-x;`只在横向上重复,`backround-repeat:repeat-y`只在竖直方向上重复
* `backround-position-x:`让背景图在x方向上移动指定距离,`backround-position-y:`让背景图在y方向上移动指定距离,`backround-position:10px 10px`让背景图在x y方向上移动指定距离,或者用`background:url(...) 10px 10px norepeat`简写

* 实现输入框最右侧插入图片，且不影响输入:
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
</head>
<body>
    <div style="position: relative;height: 48px; width: 300px;">
        <input type="text" style="height: 48px;width: 240px; padding-right: 60px">
        <div style="height: 48px;
        width: 46px;position: absolute;
        right: 0;top: 3px;
        background-image: url(user.jpg);
        background-repeat: no-repeat;
        display: inline-block;
        ">
        </div>
    </div>
</body>
</html>
```
* `border-radius=50%`可以设置边框为圆，调整数值可以让圆变为圆角矩形
* `.a:hover .b{}`可以这样实现当鼠标移动至.a下的标签内时对b下的标签设置样式,注意，b标签必须是a的子标签
* `cursor="pointer;"`当鼠标移到标签上时会变为小手.