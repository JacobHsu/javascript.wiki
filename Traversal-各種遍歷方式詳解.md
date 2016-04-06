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



for in
---
`for(var item in arr|obj){}`可以用於遍曆數組和對象
- 遍歷數組時，item表示索引值，arr示當前索引值對應的元素 arr[item]
- 遍歷對象時，item表示key值，arr表示key值對應的value值 obj[item]
```js
(function() {
    for(var i in demoArr) {
        if (i == 2) {
            return; // 函數執行被終止
            // break;  // 循環被終止
            // continue;  // 循環被跳過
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



每輪迴圈均把**物件**給另一特性名稱字串，指派給**變數**
```
for (myvar in obj){
   if(obj).hasOwnProperty(myvar){ //判斷特性名稱是否為物件的成員
	...
    }
}
```


forEach
---
`demoArr.forEach(function(arg) {})`
參數arg表示數組每一項的元素，實例如下
```js
demoArr.forEach(function(e) {
    if (e == 'CSS3') {
        return;  // 循環被跳過
        // break;   // 報錯
        // continue;// 報錯
    };
    console.log(e);
})
```
具體有以下需要注意的地方
- forEach**無法遍歷對象(Object)**
- forEach無法在IE中使用,firefox和chrome實現了該方法
- forEach無法使用break,continue跳出循環,使用return時,效果和在for循環中使用continue一致(循環被跳過)


##### do/while
當使用`continue`時，如果你將i++放在了後面，那麼i++的值將一直不會改變，最後陷入死循環。因此使用do/while一定要小心謹慎一點。
> 不建議使用do/while的方式來遍歷數組


$.each
---
`$.each(demoArr|demoObj, function(e, ele))`
可以用來遍歷數組和對象，其中e表示索引值或者key值，ele表示value值
```js
$.each(demoArr, function(e, ele) {
    console.log(e, ele);
})
```
輸出為
```js
0 "Javascript"
1 "Gulp"
2 "CSS3"
3 "Grunt"
4 "jQuery"
5 "angular"
```
需要注意的地方
- 使用`return` 或者`return true`為跳過一次循環，繼續執行後面的循環
- 使用`return false`為終止循環的執行，但是並不終止函數執行
- 無法使用break與continue來跳過循環


遍歷DOMList
---
`$(selecter).each`
專門用來遍歷DOMList
```js
$('.list li').each(function(i, ele) {
    console.log(i, ele);
    // console.log(this == ele); // true
    $(this).html(i);
    if ($(this).attr('data-item') == 'do') {
        $(this).html('data-item: do');
    };
})
```
- i: 序列值ele: 只當前被遍歷的DOM元素
- this 當前被遍歷的DOM元素，不能調用jQuery方法
- $(this) == $(ele) 當前被遍曆元素的jquery對象，可以調用jquery的方法進行dom操作


在使用 `for in` 遍歷nodeList時,需要將nodeList轉換為數組
```
var domList = document.getElementsByClassName('its');
var res = [].slice.call(domList);
for(var item in res) {}
```

### References
* JavaScript 各种遍历方式详解 #http://www.codeceo.com/article/javascript-traversal.html
* 完整实例 #https://github.com/yangbo5207/front-end-road/tree/master/16.各种遍历详解