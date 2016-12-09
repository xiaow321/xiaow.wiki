首先，我们来看一下函数 $(document).ready() 干了些什么。
这个函数中的代码只会在我们的页面加载时候运行一次，确保执行js之前页面所有的dom已经准备就绪。
通过jQuery来绑定点击事件。
$("#getMessage").on("click", function(){
})

***API***
当你需要根据服务器返回的数据来动态改变页面的时候，应用程序接口(API)就派上用场了。
记住，API——应用程序接口(Application Programming Interface)是计算机之间相互交流沟通的工具。
许多网站的应用程序接口(API)都是通过一种称为JSON格式的数据来传输的，JSON 是 JavaScript Object Notation的简写。
它通常表现为了两种形式，一种为单个对象，一种为多个对象
***API***

jQuery中获取JSON数据的方法：
$.getJSON("/json/cats.json", function(json) {
$(".message").html(JSON.stringify(json));
});
将JSON数据显示到HTML页面中：
json.forEach(function(val) {
var keys = Object.keys(val);
html += "<div class = 'cat'>";
keys.forEach(function(key) {
html += "<b>" + key + "</b>: " + val[key] + "<br>";
});
html += "</div><br>";
});
我们使用.forEach()函数来循环遍历JSON数据写到htmll变量中。