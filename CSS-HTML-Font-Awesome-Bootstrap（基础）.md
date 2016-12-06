用link标签来引入谷歌字体
代码如下：<link href="https://fonts.gdgdocs.org/css?family=Lobster" rel="stylesheet" type="text/css">
或者 <link rel="stylesheet" type="text/css" href="http://fonts.googleapis.com/css?family=Lobster">
有几种默认的字体是所有浏览器都可用的，包括Monospace、Serif和Sans-Serif。
你可以应用多个class到一个元素，只需要在多个class之间用空格分开即可。
alt属性，也被称为alt text, 是当图片无法加载时显示的替代文本。
占位符(placeholder text)是用户在input(输入)框输入任何东西之前放置在input(输入)框中的预定义文本。placeholder=""
form装各种input form的action属性表示将要把表单提交到的地址。
在input标签中 加入required属性，表示必填。required在Safari中不支持。
每一个单选和复选按钮都应该嵌套在它自己的label(标签)元素中。
id 属性应该是唯一的，虽然浏览器并不强制唯一，但基于最佳实践，这一点是被广泛认可的，所以请不要给一个以上的元素设置相同的 id 属性。
id在jquery中特别好用。
CSS覆盖时，在 HTML 中这些 class 如何排序是无所谓的。然而，在 <style> 部分中 class 声明的顺序却非常重要，第二个声明总是比第一个具有优先权。
id 属性总是具有更高的优先级。
行内样式将覆盖所有style中定义的CSS样式。
color: pink !important;当你需要确保某元素具有指定的 CSS 时，你可以使用 !important。
0 是 hex code（十六进制编码）中最小的一个，它代表颜色的完全缺失。
F 是 hex code（十六进制编码）中最大的一个，它代表最大可能的亮度。
rgb()
流行的响应式框架Bootstrap。Bootstrap将会根据你的屏幕的大小来调整HTML元素的大小 —— 强调 响应式设计的概念。
你仅需要通过添加下列代码到你的HTML开头来将Bootstrap添加到任意应用中：
<link rel="stylesheet" href="//cdn.bootcss.com/bootstrap/3.3.1/css/bootstrap.min.css"/>
container-fluid
img-responsive
form-control
text-center
btn btn-bloke
btn-primary btn-info btn-danger
Bootstraps 的12列网格布局
class属性 col-md-* 。在这里，md 表示 medium (中等的)，* 代表一个数字，它指定了这个元素所占的列宽。通过此图表的属性设置可知，在中等大小的屏幕上(例如笔记本电脑)，元素的列宽被指定了。
使用 col-xs-* ，其中 xs 是 extra small 缩写（应用于较小的屏幕，比如手机屏幕），* 是你需要填写的数字，代表在一行中,各个元素应该占的列宽。
父div 元素需要设置 class 属性 row 。每一个子元素都需要各自被一个div包围，上述class属性设置在各自的div中。
用 span 标签来创建行内元素。通过使用 span 元素，你可以把几个元素放在一起。你甚至可以用此为一个元素的不同部分指定样式。
Bootstrap使用响应式栅格系统，这使得把元素放入行内并为每个元素指定宽度变得很容易。
Font Awesome 是一个非常方便的图标库。这些图标都是矢量图形，被保存在 .svg 的文件格式中。这些图标就和字体一样，你可以通过像素单位指定它们的大小，它们将会继承其父HTML元素的字体大小。
只需要在你的 HTML 头部增加下列代码即可:<link rel="stylesheet" href="//cdn.bootcss.com/font-awesome/4.2.0/css/font-awesome.min.css"/>
i 元素起初一般是让其它元素有斜体(italic)的功能，不过现在一般用来指代图标。你可以将 Font Awesome 中的 class 属性添加到 i 元素中，把它变成一个图标。比如：<i class="fa fa-info-circle"></i>
fa-trash fa-thumber-up  fa-paper-plane 