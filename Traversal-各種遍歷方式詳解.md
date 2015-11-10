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



### References
* JavaScript 各种遍历方式详解 #http://www.codeceo.com/article/javascript-traversal.html