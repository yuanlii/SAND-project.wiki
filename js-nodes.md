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




