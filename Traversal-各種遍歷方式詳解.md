數組和json對像如下:
```js
var demoArr = ['Javascript', 'Gulp', 'CSS3', 'Grunt', 'jQuery', 'angular'];
var demoObj = {
    aaa: 'Javascript',
    bbb: 'Gulp',
    ccc: 'CSS3',
    ddd: 'Grunt',
    eee: 'jQuery',
    fff: 'angular'
};

```

for
---
```js
(function() {
    for(var i=0, len=demoArr.length; i<len; i++) {
        if (i == 2) {
            // return; // 函數執行被終止
            // break; // 循環被終止
            continue; // 循環被跳過
        };
        console.log('demo1Arr['+ i +']:' + demo1Arr[i]);
    }
})();
```

關於for循環，有幾點需要注意

* for循環中的`i`在循環結束之後任然存在與作用域中，為了避免影響作用域中的其他變量，使用函數自執行的方式將其隔離起來`()()` ;
* 避免使用`for(var i=0; i<demo1Arr.length; i++){}`  的方式，這樣的_數組長度每次都被計算_，效率低於上面的方式。也可以將變量聲明放在for的前面來執行，提高閱讀性



##### for in

`for(var item in arr|obj){}` 可以用于遍历数组和对象
- 遍历数组时，item表示索引值，arr表示当前索引值对应的元素   arr[item]
- 遍历对象时，item表示key值，arr表示key值对应的value值   obj[item]
```js
(function() {
    for(var i in demoArr) {
        if (i == 2) {
            return; // 函数执行被终止
            // break;  // 循环被终止
            // continue;  // 循环被跳过
        };
        console.log('demoArr['+ i +']:' + demoArr[i]);
    }
    console.log('-------------');
})();
```
關於`for in`，有以下幾點需要注意：
- 在for循環與for in循環中，`i`值都會在循環結束之後保留下來。因此使用函數自執行的方式避免。。
- 使用return，break，continue跳出循環都與for循環一致，不過關於return需要注意，在函數體中，return表示函數執行終止，就算是循環外面的代碼，也不再繼續往下執行。而break僅僅只是終止循環，後面的代碼會繼續執行。
```js
function res() {
    var demoArr = ['Javascript', 'Gulp', 'CSS3', 'Grunt', 'jQuery', 'angular'];

    for(var item in demoArr) {
        if (item == 2) {
            return;
        };
        console.log(item, demoArr[item]);
    }
    console.log('desc', 'function res'); //不會執行
}
```

### References
* JavaScript 各种遍历方式详解 #http://www.codeceo.com/article/javascript-traversal.html