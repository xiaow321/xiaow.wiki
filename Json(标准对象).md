JSON是JavaScript Object Notation的缩写，它是一种数据交换格式。
把任何JavaScript对象变成JSON，就是把这个对象序列化成一个JSON格式的字符串，这样才能够通过网络传递给其他计算机。
如果我们收到一个JSON格式的字符串，只需要把它反序列化成一个JavaScript对象，就可以在JavaScript中直接使用这个对象了。
JSON的字符串规定必须用双引号""，Object的键也必须用双引号""。
字符集必须是UTF-8
JSON.stringify(xiaoming); 
JSON.stringify(xiaoming, null, '  ');其中，第二个参数可以是指定的属性，也可以是函数。
如果我们还想要精确控制如何序列化小明，可以给xiaoming定义一个toJSON()的方法，直接返回JSON应该序列化的数据。
拿到一个JSON格式的字符串，我们直接用JSON.parse()把它变成一个JavaScript对象。
JSON.parse()还可以接收一个函数，用来转换解析出的属性。