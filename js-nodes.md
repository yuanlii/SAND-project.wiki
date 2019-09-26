类似于python if __name__ == '__main__:
```javascript
window.onload = function() {
    //do something
}
```

Update node info:
在d3里append data, update data需要分三步：在initialize的时候不需要先放入data, 而是在之后create new case的时候可以update

```d3.js
// Update node info 
function updateNodeInfo(d){
    console.log('update --- ', d);

    var plot = d3.select("#infobox")
        .selectAll("g")
        .data([d], function(d) {
            console.log('data', d)
            return d.properties.name; 
        })
    
    // new case
    var entering = plot.enter()
        .append("svg:g")
            .append("svg:text")
                // .attr("dy", ".35em")
                .attr("x", 100)
                .attr("y", 100)
                .attr("text-anchor", "middle")
                .text(function(d){
                    console.log('enter text', d.properties.name);
                    return d.properties.name;
                })
                .attr("class","title");
    
    // remove case
    plot.exit()
        .remove();
}
```

### d3 load data
```javascript
function loadTraceData() {
    data = d3.csv("trace_data_09232019.csv", function(data) {
      console.log(data)
    });
}
```

## Js 基本语法
一个完整的赋值语句：
```js
var x = 1;
```
JavaScript的语法和Java语言类似，每个语句以;结束，语句块用{...}。但是，JavaScript并不强制要求在每个语句的结尾加;，浏览器中负责执行JavaScript代码的引擎会自动在每个语句的结尾补上;。

语句块是一组语句的集合，例如，下面的代码先做了一个判断，如果判断成立，将执行{...}中的所有语句：
```js
if (2 > 1) {
    x = 1;
    y = 2;
    z = 3;
}
```
注意:花括号{...}内的语句具有缩进，通常是4个空格。缩进不是JavaScript语法要求必须的，但缩进有助于我们理解代码的层

两种注释方法：
- // 注释一行
- /*..*/ 注释多行

JavaScript的对象是一组由键-值组成的无序集合： --> 类似dictionary?
```js
var person = {
    name: 'Bob',
    age: 20,
    tags: ['js', 'web', 'mobile'],
    city: 'Beijing',
    hasCar: true,
    zipcode: null
};
```
上述person对象一共定义了6个键值对，其中每个键又称为对象的属性，例如，person的name属性为'Bob'，zipcode属性为null。

### 变量赋值
可以把任意数据类型赋值给变量，同一个变量可以反复赋值，而且可以是不同类型的变量，但是要注意只能用var申明一次，例如：
```js
var a = 123; // a的值是整数123
a = 'ABC'; // a变为字符串
```
这种变量本身类型不固定的语言称之为动态语言, 区别于java等的静态语言。

要显示变量内容：
要显示变量的内容，可以用console.log(x)，打开Chrome的控制台就可以看到结果。
使用console.log()代替alert()的好处是可以避免弹出烦人的对话框。

如果一个变量没有通过var申明就被使用，那么该变量就自动被申明为全局变量：
```js
i = 10; // i现在是全局变量
```
使用var申明的变量则不是全局变量，它的范围被限制在该变量被申明的函数体内（函数的概念将稍后讲解），同名变量在不同的函数体内互不冲突。

### strict模式
不用var申明的变量会被视为全局变量，为了避免这一缺陷，所有的JavaScript代码都应该使用strict模式。

## 字符串
### 多行字符串：
```js
`这是一个
多行
字符串`;
```

### 模板字符串
可以用加号将多行字符串连起来：
```js
var name = '小明';
var age = 20;
var message = '你好, ' + name + ', 你今年' + age + '岁了!';
alert(message);
```

ES6新增了一种模板字符串，表示方法和上面的多行字符串一样，但是它会自动替换字符串中的变量：
```js
var name = '小明';
var age = 20;
var message = `你好, ${name}, 你今年${age}岁了!`;
alert(message);
```
### 大小写
toUpperCase()把一个字符串全部变为大写:
```js
var s='Hello';
s.toUpperCase();
```
toLowerCase()把一个字符串全部变为小写：

### indexOf()
```js
var s= 'hello, world';
s.indexOf('world'); // 返回7
s.indexOf('World'); // 没有找到指定的子串，返回-1
```
### substring
substring()返回指定索引区间的子串：
```js
var s = 'hello, world'
s.substring(0,5); // 从索引0开始到5（不包括5），返回'hello'
```

## 数组 (Array)
- 要取得Array的长度，直接访问length属性
- indexOf()
- slice()
```js
var arr = ['A', 'B', 'C', 'D', 'E', 'F', 'G'];
arr.slice(0, 3); // 从索引0开始，到索引3结束，但不包括索引3: ['A', 'B', 'C']
arr.slice(3); // 从索引3开始到结束: ['D', 'E', 'F', 'G']
```
如果不给slice()传递任何参数，它就会从头到尾截取所有元素。利用这一点，我们可以很容易地复制一个Array：
```js
var arr = ['A', 'B', 'C', 'D', 'E', 'F', 'G'];
var aCopy = arr.slice();
aCopy; // ['A', 'B', 'C', 'D', 'E', 'F', 'G']
aCopy === arr; // false
```

### Push & Pop
- push()向Array的末尾添加若干元素
- pop()则把Array的最后一个元素删除
```js
var arr = [1, 2];
arr.push('A', 'B'); // 返回Array新的长度: 4
arr; // [1, 2, 'A', 'B']
arr.pop(); // pop()返回'B'
arr; // [1, 2, 'A']
arr.pop(); arr.pop(); arr.pop(); // 连续pop 3次
arr; // []
arr.pop(); // 空数组继续pop不会报错，而是返回undefined
arr; // []
```
- unshift和shift:
  - unshift: 往array头部添加若干元素
  - shift: 把array的第一个元素删掉
```js
var arr = [1, 2];
arr.unshift('A', 'B'); // 返回Array新的长度: 4
arr; // ['A', 'B', 1, 2]
arr.shift(); // 'A'
arr; // ['B', 1, 2]
arr.shift(); arr.shift(); arr.shift(); // 连续shift 3次
arr; // []
arr.shift(); // 空数组继续shift不会报错，而是返回undefined
arr; // []
```
- sort()
```js
arr.sort();
```
- reverse()
```js
arr.reverse(); 
```
- splice():
splice()方法是修改Array的“万能方法”，它可以从指定的索引开始删除若干元素，然后再从该位置添加若干元素：
```js
var arr = ['Microsoft', 'Apple', 'Yahoo', 'AOL', 'Excite', 'Oracle'];
// 从索引2开始删除3个元素,然后再添加两个元素:
arr.splice(2, 3, 'Google', 'Facebook'); // 返回删除的元素 ['Yahoo', 'AOL', 'Excite']
arr; // ['Microsoft', 'Apple', 'Google', 'Facebook', 'Oracle']
// 只删除,不添加:
arr.splice(2, 2); // ['Google', 'Facebook']
arr; // ['Microsoft', 'Apple', 'Oracle']
// 只添加,不删除:
arr.splice(2, 0, 'Google', 'Facebook'); // 返回[],因为没有删除任何元素
arr; // ['Microsoft', 'Apple', 'Google', 'Facebook', 'Oracle']
```

- concat()
concat()方法把当前的Array和另一个Array连接起来，并返回一个新的Array
```js
var arr = ['A', 'B', 'C'];
var added = arr.concat([1, 2, 3]);
added; // ['A', 'B', 'C', 1, 2, 3]
arr; // ['A', 'B', 'C']
```
- join
join()方法是一个非常实用的方法，它把当前Array的每个元素都用指定的字符串连接起来，然后返回连接后的字符串：
```js
var arr = ['A', 'B', 'C', 1, 2, 3];
arr.join('-'); // 'A-B-C-1-2-3'
```

## 对象
- JavaScript的对象是一种无序的集合数据类型，它由若干键值对组成。
- JavaScript用一个{...}表示一个对象，键值对以xxx: xxx形式申明，用,隔开。注意，最后一个键值对不需要在末尾加,，如果加了，有的浏览器（如低版本的IE）将报错。
- JavaScript的对象是动态类型，你可以自由地给一个对象添加或删除属性
```js
var xiaoming = {
    name: '小明'
};
xiaoming.age; // undefined
xiaoming.age = 18; // 新增一个age属性
xiaoming.age; // 18
delete xiaoming.age; // 删除age属性
xiaoming.age; // undefined
delete xiaoming['name']; // 删除name属性
xiaoming.name; // undefined
delete xiaoming.school; // 删除一个不存在的school属性也不会报错
```
如果我们要检测xiaoming是否拥有某一属性，可以用in操作符：
```js
'name' in xiaoming; // true
```

## 条件判断
if () {...} else {...}
```js
var age = 20;
if (age >= 18) { // 如果age >= 18为true，则执行if语句块
    alert('adult');
} else { // 否则执行else语句块
    alert('teenager');
}
```
其中else语句是可选的。如果语句块只包含一条语句，那么可以省略{}：--> 小心，最好都加上

### 多行条件判断
```js
if (...) {...} else if {...} else {...}
```

## 循环遍历
for循环:来循环执行语句块
- 初始条件
- 结束条件
-递增条件

一个例子：
```js
var arr = ['Apple', 'Google', 'Microsoft'];
var i, x;
for (i=0; i<arr.length; i++) {
    x = arr[i];
    console.log(x);
}
```
for循环的3个条件都是可以省略的，如果没有退出循环的判断条件，就必须使用break语句退出循环，否则就是死循环

### for ... in ..
for循环的一个变体是for ... in循环，它可以把一个对象的所有属性依次循环出来：=> 相当于得到dictionary的keys
```js
var o = {
    name: 'Jack',
    age: 20,
    city: 'Beijing'
};
for (var key in o) {
    console.log(key);  // 'name', 'age', 'city'
}
```
要过滤掉对象继承的属性，用hasOwnProperty()来实现:
```js
var o = {
    name: 'Jack',
    age: 20,
    city: 'Beijing'
};
for (var key in o) {
    if o.hasOwndProperty(key) {
        console.log(key); // 'name', 'age', 'city'
    }
}
```
由于Array也是对象，而它的每个元素的索引被视为对象的属性，因此，for ... in循环可以直接循环出Array的索引：
```js
var a = ['A', 'B', 'C'];
for (var i in a) {
    console.log(i); // '0', '1', '2'
    console.log(a[i]); // 'A', 'B', 'C'
}
```

### While loop
```js
var x = 0;
var n = 99;
while (n > 0) {
    x = x+n;
    n = n-2;
}
x;
```

### do ... while
最后一种循环是do { ... } while()循环，它和while循环的唯一区别在于，不是在每次循环开始的时候判断条件，而是在每次循环完成的时候判断条件：
```js
var n = 0;
do {
    n = n+1;
} while  (n <100);
n; // 100
```
用do { ... } while()循环要小心，循环体会至少执行1次，而for和while循环则可能一次都不执行。


请利用循环遍历数组中的每个名字，并显示Hello, xxx!：
```js
var arr = ['Bart', 'Lisa', 'Adam'];
arr.sort();  // 正序
//倒序arr.reverse();

for(var i=0;i<arr.length;i++)
{console.log(`Hello,${arr[i]}`);}

var i=0;
while(i<arr.length)
{
console.log(`Hello,${arr[i]}`);
i++;
}
```

用while loop遍历：
```js
var i = 0;
while (i<arr.length) {
    console.log(`hello, ${arr[i]}`);
    i++;
}
```

### Generator
for ... of ... vs. for .. in ..:
for..of..只循环自身元素：
```js
var a = ['A', 'B', 'C'];
a.name = 'Hello';
for (var x of a) {
    console.log(x); // 'A', 'B', 'C'
}
```
更好的方式是直接使用iterable内置的forEach方法：
- 针对array:
```js
a.forEach(function (element, index, array) {
```
- 针对set:
```js
var s = new Set(['A', 'B', 'C']);
s.forEach(function (element, sameElement, set) {
    console.log(element);
});
```
- Map的回调函数参数依次为value、key和map本身：
```js
var m = new Map([[1,'x'],[2, 'y'],[3, 'z']]);
m.forEach(function) (value, key, map) {
    console.log(value);
});
```
- 最一般的情况，只需获得array里的element
```js
var a = ['A','B','C'];
a.forEach(function (element) {
    console.log(element);
})
```

## Map/Set
Map是一组键值对的结构，具有极快的查找速度。
```js
var names = ['Michael', 'Bob', 'Tracy'];
var scores = [95, 75, 85];
```
建一个map:
```js
var m = new Map([['Michael', 95], ['Bob', 75], ['Tracy', 85]]);
m.get('Michael'); // 95
```
用new Map()来建一个new mapping, 然后用set来将value放入dictionary之中
```js
var m = new Map();
m.set('Adam',97);
m.set('Bob',90);
m.has('Adam'); // 是否存在key 'Adam': true
m.get('Adam'); // 67
m.delete('Adam'); // 删除key 'Adam'
```

### Set
```js
var s1 = new Set(); // 空Set
var s2 = new Set([1, 2, 3]); // 含1, 2, 3
```
用add添加元素：
```js
s.add(4);
s; // Set {1, 2, 3, 4}
```
通过delete(key)方法可以删除元素：
```js
var s = new Set([1, 2, 3]);
s; // Set {1, 2, 3}
s.delete(3);
```
Map和Set是ES6标准新增的数据类型

### Iterable
具有iterable类型的集合可以通过新的for ... of循环来遍历。
```js
var a = ['A', 'B', 'C'];
var s = new Set(['A', 'B', 'C']);
var m = new Map([[1, 'x'], [2, 'y'], [3, 'z']]);
for (var x of a) {
    console.log(x); //遍历array
}

for (var x of s) {
    console.log(x); //遍历set
}

for (var x of m) {
    console.log(x[0] + '=' + x[1]); // 遍历map
}

```

注意：for .. in...遍历得到的是key(包括index), for ... of ...遍历得到的是value本身

## 定义函数
第一种定义函数的方式：
```js
function abs(x) {
    if (x>=0) {
        return x;
    } else {
        return -x;
    }
}
```

第二种定义函数的方式：(匿名函数）
```js
var abs = function (x) {
    if (x>=0) {
        return x;
    } else {
        return -x;
    }
}; 
```
但是，这个匿名函数赋值给了变量abs，所以，通过变量abs就可以调用该函数。
上述两种定义完全等价，注意第二种方式按照完整语法需要在函数体末尾加一个;，表示赋值语句结束。

arguments只在函数内部起作用，并且永远指向当前函数的调用者传入的所有参数, e.g.,:
```js
function foo (x) {
    console.log('x= '+x);
    for (var i=0; i<arguments.length; i++) {
         console.log('arg '+i+'='+arguments[i]);
    }
}
foo(100,200,300) 
```
利用arguments，你可以获得调用者传入的所有参数, e.g.,:
```js
function abs() {
    if (arguments.length === 0) {
        return 0;
    }
    var x = arguments[0];
    return x >= 0 ? x : -x;
}

abs(10); // 10
```
arguments最常用于判断传入参数的个数:
```js
// foo(a[, b], c)
// 接收2~3个参数，b是可选参数，如果只传2个参数，b默认为null：
function foo(a, b, c) {
    if (arguments.length === 2) {
        // 实际拿到的参数是a和b，c为undefined
        c = b; // 把b赋给c
        b = null; // b变为默认值
    }
    // ...
}
```

## rest参数
原因在于，JavaScript函数允许接收任意个参数
```js
function foo(a, b, ...rest) {
    console.log('a = ' + a);
    console.log('b = ' + b);
    console.log(rest);
}

foo(1, 2, 3, 4, 5);
// 结果:
// a = 1
// b = 2
// Array [ 3, 4, 5 ]
```
rest参数只能写在最后，前面用...标识，从运行结果可知，传入的参数先绑定a、b，多余的参数以数组形式交给变量rest，所以，不再需要arguments我们就获取了全部参数。

由于JavaScript的函数可以嵌套，此时，内部函数可以访问外部函数定义的变量，反过来则不行：
```js
function foo() {
    var x = 1;
    function bar() {
        var y = x + 1; // bar可以访问foo的变量x!
    }
    var z = y + 1; // ReferenceError! foo不可以访问bar的变量y!
}
```
这说明JavaScript的函数在查找变量时从自身函数定义开始，从“内”向“外”查找。如果内部函数定义了与外部函数重名的变量，则内部函数的变量将“屏蔽”外部函数的变量。

## 变量作用域与解构赋值
参考教程：[廖雪峰](https://www.liaoxuefeng.com/wiki/1022910821149312/1023021187855808)
### 变量提升
根据这一特性，最好在定义function的时候先申明所有变量。
```js
function foo() {
    var
        x = 1, // x初始化为1
        y = x + 1, // y初始化为2
        z, i; // z和i为undefined
    // 其他语句:
    for (i=0; i<100; i++) {
        ...
    }
}
```

顶层函数的定义也被视为一个全局变量，并绑定到window对象：
```js
'use strict';

function foo() {
    alert('foo');
}

foo(); // 直接调用foo()
window.foo(); // 通过window.foo()调用

### 减少全局变量冲突
```js
// 唯一的全局变量MYAPP:
var MYAPP = {};

// 其他变量:
MYAPP.name = 'myapp';
MYAPP.version = 1.0;

// 其他函数:
MYAPP.foo = function () {
    return 'foo';
};
```
把自己的代码全部放入唯一的名字空间MYAPP中，会大大减少全局变量冲突的可能。 (针对多个js files并存的情况）

### 局部作用域
由于JavaScript的变量作用域实际上是函数内部，我们在for循环等语句块中是无法定义具有局部作用域的变量的：
```js
'use strict';

function foo() {
    for (var i=0; i<100; i++) {
        //
    }
    i += 100; // 仍然可以引用变量i
}
```
为了解决块级作用域，ES6引入了新的关键字let，用let替代var可以申明一个块级作用域的变量：
```js
'use strict';

function foo() {
    var sum = 0;
    for (let i=0; i<100; i++) {
        sum += i;
    }
    // SyntaxError:
    i += 1;
}
```

### 常量
ES6标准引入了新的关键字const来定义常量，const与let都具有块级作用域：
```js
'use strict';

const PI = 3.14;
PI = 3; // 某些浏览器不报错，但是无效果！
PI; // 3.14

### 解构赋值
传统做法:
```js
var array = ['hello', 'JavaScript', 'ES6'];
var x = array[0];
var y = array[1];
var z = array[2];
```
ES6可以采用解构赋值：
```js
var [x, y, z] = ['hello', 'JavaScript', 'ES6'];
```

需要从一个对象中取出若干属性，也可以使用解构赋值，便于快速获取对象的指定属性：
```js
'use strict';

var person = {
    name: '小明',
    age: 20,
    gender: 'male',
    passport: 'G-12345678',
    school: 'No.4 middle school'
};
var {name, age, passport} = person;
```

在解构赋值的时候要注意对应关系：
```js
var person = {
    name: '小明',
    age: 20,
    gender: 'male',
    passport: 'G-12345678',
    school: 'No.4 middle school',
    address: {
        city: 'Beijing',
        street: 'No.1 Road',
        zipcode: '100001'
    }
};
var {name, address: {city, zip}} = person;
name; // '小明'
city; // 'Beijing'
zip; // undefined, 因为属性名是zipcode而不是zip
// 注意: address不是变量，而是为了让city和zip获得嵌套的address对象的属性:
address; // Uncaught ReferenceError: address is not defined
```
使用解构赋值可以减少代码量，但是，需要在支持ES6解构赋值特性的现代浏览器中才能正常运行。目前支持解构赋值的浏览器包括Chrome，Firefox，Edge等。

## 方法
在一个对象中绑定函数，称为这个对象的方法。
对对象的定义：
```js
var xiaoming = {
    name: '小明',
    birth: 1990
};
```
可以给object绑定函数：
```js
var xiaoming = {
    name: '小明',
    birth: 1990,
    age: function () {
        var y = new Date().getFullYear();
        return y - this.birth;
    }
};
```
绑定到对象上的函数称为方法，和普通函数也没啥区别
在一个方法内部，this是一个特殊变量，它始终指向当前对象，也就是xiaoming这个变量。

易错点：
要保证this指向正确，必须用obj.xxx()的形式调用
```js
var fn = xiaoming.age; // 先拿到xiaoming的age函数
fn(); // NaN
```
注意在function内嵌套function,也会导致this的指向undefined

### Apply
要指定函数的this指向哪个对象，可以用函数本身的apply方法，它接收两个参数，第一个参数就是需要绑定的this变量，第二个参数是Array，表示函数本身的参数。
```js
function getAge() {
    var y = new Date().getFullYear();
    return y - this.birth;
}

var xiaoming = {
    name: '小明',
    birth: 1990,
    age: getAge
};

xiaoming.age(); // 25
getAge.apply(xiaoming, []); // 25, this指向xiaoming, 参数为空
```
call类似
```js
function.apply(this变量, array) //需要以整个array的格式传入
function.call(this变量, A,B,C...)  //按顺序传入
```

利用apply()，我们还可以动态改变函数的行为 => 写新function，基于旧function
本章参考tutorial - [廖雪峰-方法](https://www.liaoxuefeng.com/wiki/1022910821149312/1023023754768768)

## 高阶函数
一个function作为input，parse进另一个function
```js
function add(x, y, f) {
    return f(x) + f(y);
}
```

### map/reduct
```js
var arr = [1, 2, 3, 4, 5, 6, 7, 8, 9];
var results = arr.map(pow); // [1, 4, 9, 16, 25, 36, 49, 64, 81]
console.log(results);
```
- 在map()这个方法中传入pow这个function

不用map()来实现，需要一个for loop：
```js
var f = function (x) {
    return x * x;
}; //js中每写一行都会有自动分号

var arr = [1,2,3,4,5];
var result = [];
for (var i=0; i < arr.length; i++) {
    result.push(f(arr[i]));
}
```
### reduce
Array的reduce()把一个函数作用在这个Array的[x1, x2, x3...]上，这个函数必须接收两个参数，reduce()把结果继续和序列的下一个元素做累积计算，其效果就是： --> 有点像recursion?
```js
[x1, x2, x3, x4].reduce(f) = f(f(f(x1, x2), x3), x4)
```
对array求和，用reduce来实现：
```js
var arr = [];
arr.reduce(function (x,y) {
    return x+y;
})
```

一些练习：
练习一：利用reduce()求积：
```js
function product(arr) {
    var tr =  arr.reduce(function(x,y){
        return x * y;   
     });    
  return tr;}
```
练习二 ：不要使用JavaScript内置的parseInt()函数， 利用map和reduce操作实现一个string2int()函数：
```js
function string2int(s) {
    var ss = s.split('');  function toInt(x) {
     return +x;  
    }
    
    var number = ss.map(toInt);    
    var num = number.reduce( (x,y) => x*10 +y);   
    return num;
}
```
练习三 ：请把用户输入的不规范的英文名字，变为首字母大写，其他小写的规范名字。输入：['adam', 'LISA', 'barT']，输出：['Adam', 'Lisa', 'Bart']。
```js
function normalize(arr) {
    return arr.map(v=>v.substring(0,1).toUpperCase()
        +v.substring(1,v.length).toLowerCase());
}
```

练习4: 小明希望利用map()把字符串变成整数，他写的代码很简洁：
```js
var arr = ['1', '2', '3'];
var r;
r = arr.map(v=>+v);
console.log(r);
```

参考[javascript official documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map)

## Sort
要按数字大小排序，我们可以这么写：
```js
var arr = [10, 20, 1, 2];
arr.sort(function (x,y) {
    if (x<y) {
         return -1;
    }
    if ( x>y) {
         return 1;
    }
    return 0;
});
console.log(arr); // [1, 2, 10, 20]
```

倒序排列：
```js
var arr = [10, 20, 1, 2];
arr.sort(function (x, y) {
    if (x < y) {
        return 1;
    }
    if (x > y) {
        return -1;
    }
    return 0;
}); // [20, 10, 2, 1]
```

排序应该忽略大小写，按照字母序排序。
```js
var arr = ['Google', 'apple', 'Microsoft'];
arr.sort(function (s1,s2) {
    x1 = s1.toLowerCase();
    x2 = s2.toLowerCase();
    if (x1 < x2) {
         return -1;
    }
    if (x1 > x2) {
         return 1;
    }
    return 0;
});
```

array的另一方法：
- every()方法可以判断数组的所有元素是否满足测试条件。
```js
var arr = ['Apple', 'pear', 'orange'];
console.log(arr.every(function (s) {
    return s.length > 0;
})); // true, 因为每个元素都满足s.length>0

console.log(arr.every(function (s) {
    return s.toLowerCase() === s;
})); // false, 因为不是每个元素都全部是小写
```
- find():
方法用于查找符合条件的第一个元素，如果找到了，返回这个元素，否则，返回undefined
```js
var arr = ['Apple', 'pear', 'orange'];
console.log(arr.find(function (s) {
    return s.toLowerCase() === s;
})); // 'pear', 因为pear全部是小写

console.log(arr.find(function (s) {
    return s.toUpperCase() === s;
})); // undefined, 因为没有全部是大写的元素
```
- findIndex()
也是查找符合条件的第一个元素，不同之处在于findIndex()会返回这个元素的索引，如果没有找到，返回-1

- forEach()
把每个元素依次作用于传入的函数，但不会返回新的数组。forEach()常用于遍历数组
```js
var arr = ['Apple', 'pear', 'orange'];
arr.forEach(console.log);
//Apple
//pear
//orange
```

## 闭包 - 函数作为返回值 （important!)
- [参考教程](https://www.liaoxuefeng.com/wiki/1022910821149312/1023021250770016)

一般sum的function是这样的：
```js
function sum(arr) {
    return arr.reduce(function (x,y) {
         return x+y;
    });
}
sum([1,2,3,4,5]); //15
```
假如在后面的function中需要再进行计算, 则可以return 一个function:
```js
function lazy_sum(arr) {
    var sum = function () {
         return arr.reduce(function (x,y) {
              return x + y;
         });
    }
    return sum;
}
```
返回的是一个求和函数:
```js
var f = lazy_sum([1,2,3,4,5]); // function sum()
```
调用函数f时，才真正计算求和的结果：
```js
f(); // 15
```
当我们调用lazy_sum()时，每次调用都会返回一个新的函数;
注意返回的函数并没有立刻执行，而是直到调用了f()才执行

## 箭头函数
ES6标准新增了一种新的函数：Arrow Function（箭头函数）。
箭头函数相当于匿名函数，并且简化了函数定义
```js
x => x * x
```
相当于：
```js
function (x) {
    return x * x;
}
```
几种常见写法：
1.只包含一个表达式, 省略 {...} 和return
```js
x => x*x;
```
2.包含多条语句, 不能省略{...}
x => {...}
```js
x => {
    if (x>0) {
        return x * x;
    }
    else {
        return -x*x;
    }
}
```
3.如果参数不是一个，就需要用括号()括起来：
```js
// 两个参数:
(x, y) => x * x + y * y
```
4.要返回一个对象
```js
// SyntaxError:
x => { foo: x }
```
应该改为
```js
/ ok:
x => ({ foo: x })
```

### this:
用this在箭头式function里面，可以一直指向object, 可以解决之前在function里定义function导致this指向不明报错的问题
```js
var obj = {
    birth: 1990,
    getAge: function () {
        var b = this.birth; // 1990
        var fn = () => new Date().getFullYear() - this.birth; // this指向obj对象
        return fn();
    }
};
obj.getAge(); // 25
```
对比之前：
```js
var obj = {
    birth: 1990,
    getAge: function () {
        var b = this.birth; // 1990
        var fn = function () {
            return new Date().getFullYear() - this.birth; // this指向window或undefined
        };
        return fn();
    }
};
```
由于this在箭头函数中已经按照词法作用域绑定了，所以，用call()或者apply()调用箭头函数时，无法对this进行绑定:
```js
var obj = {
    birth: 1990,
    getAge: function (year) {
        var b = this.birth; // 1990
        var fn = (y) => y - this.birth; // this.birth仍是1990
        return fn.call({birth:2000}, year);
    }
};
obj.getAge(2015); // 25
```
练习：请使用箭头函数简化排序时传入的函数：
```js
arr.sort((x, y) => {
    return x-y;
});
console.log(arr); // [1, 2, 10, 20]
```

## generator
一般定义函数：
```js
function foo(x) {
    return x + x;
}

var r = foo(1);
```
函数只能返回一次，所以必须返回一个Array。如果换成generator，就可以一次返回一个数，不断返回多次。

generator的写法：
```js
function* fib(max) {
    var
        t,
        a = 0,
        b = 1,
        n = 0;
    while (n < max) {
        yield a;
        [a, b] = [b, a + b];
        n ++;
    }
    return;
}
```
直接调用generator会报错：
```js
fib(5);
```
需要先赋给一个variable,然后再用next():
```js
var f = fib(5);
f.next(); // {value: 0, done: false}
f.next(); // {value: 1, done: false}
f.next(); // {value: 1, done: false}
f.next(); // {value: 2, done: false}
f.next(); // {value: 3, done: false}
f.next(); // {value: undefined, done: true}
```
done表示这个generator是否已经执行结束了。如果done为true，则value就是return的返回值。当执行到done为true时，这个generator对象就已经全部执行完毕，不要再继续调用next()了。

第二个方法是直接用for ... of循环迭代generator对象，这种方式不需要我们自己判断done：
```js
for (var x of fib(10)) {
    console.log(x); // 依次输出0, 1, 1, 2, 3, ...
}
```
generator还有另一个巨大的好处，就是把异步回调代码变成“同步”代码。
```ajax
try {
    r1 = yield ajax('http://url-1', data1);
    r2 = yield ajax('http://url-2', data2);
    r3 = yield ajax('http://url-3', data3);
    success(r3);
}
catch (err) {
    handle(err);
}
```
- 看起来是同步，其实是异步

练习：要生成一个自增的ID，可以编写一个next_id()函数：-> 用generator实现
```js
function* next_id() {
    var current_id = 0;
    while (true) {
        current_id ++;
        yield current_id;
    }
}
```

## TODO： [标准对象](https://www.liaoxuefeng.com/wiki/1022910821149312/1023021626575072)