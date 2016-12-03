但是JavaScript的对象有个小问题，就是键必须是字符串。
为了解决这个问题，最新的ES6规范引入了新的数据类型Map。
初始化Map需要一个二维数组，或者直接初始化一个空Map。
Set和Map类似，也是一组key的集合，但不存储value。由于key不能重复，所以，在Set中，没有重复的key。
map:set get delete
set:add delete
为了统一集合类型，ES6标准引入了新的iterable类型，Array、Map和Set都属于iterable类型。
具有iterable类型的集合可以通过新的for ... of循环来遍历。for ... of循环是ES6引入的新的语法。
for ... of循环和for ... in循环有何区别？
for ... in循环由于历史遗留问题，它遍历的实际上是对象的属性名称。for ... of循环则完全修复了这些问题，它只循环集合本身的元素。
直接使用iterable内置的forEach方法，它接收一个函数，每次迭代就自动回调该函数。
由于JavaScript的函数调用不要求参数必须一致，因此可以忽略它们。
array:element index array
map:value key map
set:element sameElement set
名字不固定，但是位置是固定的
