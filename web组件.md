### BootStrap 适合做用户界面
* 响应式：当窗口大小发生变化时，页面布局也会发生变化，利用css属性`@media`:
    * `@media(min-width:700px){.c1{}}`当窗口宽度大于700px时应用指定样式
* 字体，图标，bootstrap中图标是用字体来实现的:`@font-face`
* 当要对bootstrap样式修改时，要记住将自定义样式写在导入的bs样式后面，或者为自定义样式加上`!important`使得其优先级最高：`.c1(border)`
* 因为bs的js应用了jQuery，所以在导入其js前要先导入jQuery，在head处要导入bs的css
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
    <link rel="stylesheet" href="bootstrap-3.3.7-dist/css/bootstrap.css">
    <!--导入bs样式-->
    <link rel="stylesheet" href="bootstrap-3.3.7-dist/css/bootstrap-theme.css">
    <style>
        .c1{
            border-radius: 0 !important;
        }
    </style>
<body>
<nav class="navbar navbar-default c1">
    <div class="container-fluid">
        <!-- Brand and toggle get grouped for better mobile display -->
        <div class="navbar-header">
            <button type="button" class="navbar-toggle collapsed" data-toggle="collapse"
                    data-target="#bs-example-navbar-collapse-1" aria-expanded="false">
                <span class="sr-only">Toggle navigation</span>
                <span class="icon-bar"></span>
                <span class="icon-bar"></span>
                <span class="icon-bar"></span>
            </button>
            <a class="navbar-brand" href="#"><span class="glyphicon glyphicon-film" aria-hidden="true"></span></a>
        </div>

        <!-- Collect the nav links, forms, and other content for toggling -->
        <div class="collapse navbar-collapse" id="bs-example-navbar-collapse-1">
            <ul class="nav navbar-nav">
                <li class="active"><a href="#">Link <span class="sr-only">(current)</span></a></li>
                <li><a href="#">Link</a></li>
                <li class="dropdown">
                    <a href="#" class="dropdown-toggle" data-toggle="dropdown" role="button" aria-haspopup="true"
                       aria-expanded="false">Dropdown <span class="caret"></span></a>
                    <ul class="dropdown-menu">
                        <li><a href="#">Action</a></li>
                        <li><a href="#">Another action</a></li>
                        <li><a href="#">Something else here</a></li>
                        <li role="separator" class="divider"></li>
                        <li><a href="#">Separated link</a></li>
                        <li role="separator" class="divider"></li>
                        <li><a href="#">One more separated link</a></li>
                    </ul>
                </li>
            </ul>
            <form class="navbar-form navbar-left">
                <div class="form-group">
                    <input type="text" class="form-control" placeholder="Search">
                </div>
                <button type="submit" class="btn btn-default">Submit</button>
            </form>
            <ul class="nav navbar-nav navbar-right">
                <li><a href="#">Link</a></li>
                <li class="dropdown">
                    <a href="#" class="dropdown-toggle" data-toggle="dropdown" role="button" aria-haspopup="true"
                       aria-expanded="false">Dropdown <span class="caret"></span></a>
                    <ul class="dropdown-menu">
                        <li><a href="#">Action</a></li>
                        <li><a href="#">Another action</a></li>
                        <li><a href="#">Something else here</a></li>
                        <li role="separator" class="divider"></li>
                        <li><a href="#">Separated link</a></li>
                    </ul>
                </li>
            </ul>
        </div><!-- /.navbar-collapse -->
    </div><!-- /.container-fluid -->
</nav>

<div class="btn-group">
    <button type="button" class="btn btn-success dropdown-toggle c1" data-toggle="dropdown" aria-haspopup="true"
            aria-expanded="false">Success <span class="caret"></span></button>
    <ul class="dropdown-menu">
        <li><a href="#">Action</a></li>
        <li><a href="#">Another action</a></li>
        <li><a href="#">Something else here</a></li>
        <li role="separator" class="divider"></li>
        <li><a href="#">Separated link</a></li>
    </ul>
</div>
<script src="jquery-1.12.4.js"></script>
<script src="bootstrap-3.3.7-dist/js/bootstrap.js"></script>
</body>
</html>
```
### jquery ui 适合做后台管理:[jquery ui 官网](https://jqueryui.com/)
### easy ui 适合做后台管理:[easyUI中文网](http://www.jeasyui.net/)

### bxslider实现轮播：bxslider是一款小插件，能够实现轮播功能 [bxslider](https://bxslider.com/)
* 注意，官网上下的源文件中css文件夹下的`jquery.bxslider.css`中图片路径有误，要自行修改. 
* 各项参数：![https://github.com/downtiser/HTML-CSS/blob/master/bxslider-cnf.jpg](cnf)
* 使用前要先导入其css文件和js文件，在导入js文件前要先导入jQuery
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
    <link rel="stylesheet" href="bxslider-4-4.2.12/src/css/jquery.bxslider.css">
    <style>
    </style>
</head>
<body>
<!--<ul class="bxslider">-->
    <!--<li><img src="images/game1.jpg" /></li>-->
    <!--<li><img src="images/game2.jpg" /></li>-->
    <!--<li><img src="images/game3.jpg" /></li>-->
<!--</ul>-->
<div class="bxslider">
    <div><img src="images/game1.jpg"></div>
    <div><img src="images/game2.jpg"></div>
    <div><img src="images/game3.jpg"></div>
    <div><img src="images/game4.jpg"></div>
</div>
<script src="jquery-1.12.4.js"></script>
<script src="bxslider-4-4.2.12/src/js/jquery.bxslider.js"></script>
<script>
    $(function () {
        $('.bxslider').bxSlider({
            auto: true,
            autoControls: true,
            stopAutoOnClick: true,
            pager: true,
            slideWidth: 203,
            controls:true
        });
    });
</script>
</body>
</html>
```