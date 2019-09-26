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
