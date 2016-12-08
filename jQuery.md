所有jQuery方法都是由$开始的，通常称作为 美元符号，或者简称为bling。
jQuery通过选择器来选择一个元素。
相同类名可以用索引区分。
你只需要用jQuery的.addClass()方法，就可以给元素加class了。
.removeClass()方法。
在没有document ready function以前，你的代码会在HTML没有渲染完成就执行，这样会产生bug。
jQuery有一个叫做.css()的方法能让你改变元素的CSS样式。
跟通常的CSS语法有点不同，这里CSS的属性和值是在引号内的，并且用逗号分开。
jQuery有一个.prop()的方法让你来调整元素的属性。
jQuery的.html()方法可以添加HTML标签和文字到元素，而元素之前的内容都会被方法的内容所替换掉。
我们是通过em[emphasize]标签来重写和强调标题文本的
jQuery 还有一个类似的方法叫.text()，它只能改变文本但不能修改标记。换句话说，这个方法只会把传进来的任何东西(包括标记)当成文本来显示。
jQuery 有一个.remove() 的方法可以移除HTML元素。
jQuery有一个appendTo()方法可以把选中的元素加到其他元素中。
移动元素就是剪切，拷贝元素就是复制。.clone()
两个jQuery方法合在一起使用了？这就叫方法链function chaining，使用起来很方便。
.parent()
jQuery有一个方法叫children()，它允许你访问指定元素的子元素。
jQuery 用CSS选择器来选取元素
 CSS选择器允许你按照索引顺序(从1开始)选择目标元素的所有子元素。.nth-child
jQuery里的索引是从0开始的，也就是说：:odd 选择第2、4、6个元素，因为target#2(索引为1)，target#4(索引为3)，target6(索引为5)。
even表示索引为偶数。