![js-array-operations](https://raw.githubusercontent.com/tooto1985/js-array-operations/master/main.jpg)  


[22-array-methods-of-javascript](http://www.codeceo.com/article/22-array-methods-of-javascript.html)  

arr.every(function(){});   
arr.some(function(){});   
> 若是有任何一個元素測試通過，則立即返回true，不再對其他元素進行測試。

arr.reduce(function(x,y){},0); //arr相加 相成   

arr.pop() //移除並傳回最後一個  
arr.shift() //移除並傳回第一個 通常比pop慢很多  
arr.slice(start, end) //切片 製作一個淺層複本  
arr.splice (start,deleteCount,item) //接合 陣列中移除元素並用item取代  

arr.pop() //arr del  first   
arr.shift() //arr del  last   


[Array.from()](https://msdn.microsoft.com/zh-tw/library/dn858230(v=vs.94).aspx)
```
var arr = Array.from([1, 2, 3], x => x * 10);
// arr[0] == 10;
// arr[1] == 20;
// arr[2] == 30;
```
[Advanced Code Solution](https://github.com/FreeCodeCamp/FreeCodeCamp/wiki/Algorithm-Arguments-Optional)  

取最後  
```
var array = [1,2,3,4,5,6];
console.log(array.slice(-1)); // [6]
```

合併
```
var array1 = [1,2,3];
var array2 = [4,5,6];
console.log(array1.push.apply(array1, array2)); // [1,2,3,4,5,6];
```
只是將第一個第二個數組合併在一起，同時減少內存的使用

轉換內容

[Array.prototype.map()](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Array/map)
`arr = [object,object,object]`

0:object  
id:x  
ip:"::ffff:10.5.89.1"  


```
     arr.map(function(obj){
       var regex =  /\b\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}\b/;
       obj.ip = regex.exec(obj.ip)[0];
       return obj;
    });
```
0:object  
id:x  
ip:"10.5.89.1"  

將`NodeList`轉換成數組
```
var elements = document.querySelectorAll("p"); // NodeList
var arrayElements = [].slice.call(elements); // Now the NodeList is an array
var arrayElements = Array.from(elements); // This is another way of converting NodeList 
```

[亂序](http://www.codeceo.com/article/12-useful-javascript-tips.html)
```
var list = [1,2,3];
console.log(list.sort(function() { Math.random() - 0.5 })); // [2,1,3]
```  


大量片段組成字串 放進array再做join 會比用+運算子快

[array.join(separator)](https://www.safaribooksonline.com/library/view/javascript-the-good/9780596517748/ch08.html)
```js
var a = ['a', 'b', 'c'];
a.push('d');
var c = a.join('');    // c is 'abcd';
```


Arr to sting
```
function repeatString(str,n){
	return new Array(n+1).join(str);
}
repeatString("Hi",5);//HiHiHiHiHi
```


Arr to sort (Array.prototype.sort)
```
arr= [13,24,51,3];
arr.sort(function(a,b){
	return a-b;
}); //[3,13,24,51]
```

[sort by key](http://stackoverflow.com/questions/16607557/javascript-perform-join-on-value-in-object-array)  

```
[ {name: "Joe", age: 22},
  {name: "Kevin", age: 24},
  {name: "Peter", age: 21}
].map(function(elem){
    return elem.name;
}).join(",");
```
Joe,Kevin,Peter



# [two dim array](http://stackoverflow.com/questions/966225/how-can-i-create-a-two-dimensional-array-in-javascript)

```js
var arr  = [];

var arr1 = ['00','01'];
var arr2 = ['10','11'];
var arr3 = ['20','21'];

arr.push(arr1);
arr.push(arr2);
arr.push(arr3);

alert(arr[0][1]); // '01'
alert(arr[1][1]); // '11'
alert(arr[2][0]); // '20'
```

```
var aUsers = [];

  socket.on('add user'
        socket.username = oData.username;
        socket.room = classID;
        var aRoomUsers =   aUsers[socket.room] || [];
        aRoomUsers.push(socket.username);
        aUsers[socket.room] = aRoomUsers;

```

# delete
```
    var index = aArr.indexOf(socket.username);
    aArr.splice(index, 1);
```


# Bettter

`array.length`[在循環中緩存](http://www.codeceo.com/article/12-useful-javascript-tips.html)
```
for(var i = 0, length = array.length; i < length; i++) {
    console.log(array[i]);
}
```



使用陣列解構子  
```
const arr = [1, 2, 3, 4];

// bad
const first = arr[0];
const second = arr[1];

// good
const [first, second] = arr;
```

Javascript array unique
```
var arr = [1, 2, 3, 5, 2, 8, 3, 2];

var uniqueArray = arr.filter(function(item, pos, self) {
    return self.indexOf(item) == pos;
})
console.log(uniqueArray)

console.log( Array.from(new Set(arr))) //ES6
```


> 如果数组第一个字符串元素包含了第二个字符串元素的所有字符，函数返回true  

https://repl.it/CLjU/31   
```
function mutation(arr) {
 return arr[1].toLowerCase()
              .split('')
              .every(function (letter){
                return arr[0].toLowerCase()
                             .indexOf(letter) != -1;
              });
}

mutation(["hello", "hey"]);
```


Examples
===
`Array.prototype.concat()`
`Array.prototype.filter()`
`Array.prototype.includes()`

[Algorithm Diff Two Arrays](https://github.com/FreeCodeCamp/FreeCodeCamp/wiki/Algorithm-Diff-Two-Arrays)  
```js
function diffArray(arr1, arr2) {
  return arr1
    .concat(arr2)
    .filter(
        item => !arr1.includes(item) || !arr2.includes(item)
    )
}

diffArray([1, 2, 3, 5], [1, 2, 3, 4, 5]); // [4]
```


[Array.prototype.every()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/every)  
```
[12, 5, 8, 130, 44].every(x => x >= 10); // false
[12, 54, 18, 130, 44].every(x => x >= 10); // true
```

[Array.prototype.filter()](https://developer.mozilla.org/zh-TW/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)
> filter() 方法，會建立一個在指定函數下，所有能通過該函數測試之元素的新陣列。

```
[12, 5, 8, 130, 44].filter(x => x >= 10); // [12, 130, 44]
```

### Convert objects  to a new Array.

[Array.prototype.slice.call(arguments)](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)  
```js
function list() {
  return Array.prototype.slice.call(arguments); //or [].slice.call(arguments)
}

var list1 = list(1, 2, [3,4]); // [1, 2, [3, 4]]
```

[Array.prototype.reduce()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/Reduce) 
> The reduce() method applies a function against an accumulator and each value of the array (from left-to-right) to reduce it to a single value.
 
```js

var list1 = [[0, 1], [2, 3], [4, 5]];
const flattened = arr => ( arr.reduce((a, b)=>{return a.concat(b instanceof Array ? flattened(b) : b)}, []) ); //ES6
flattened(list1); // returns [0, 1, 2, 3, 4, 5]
```


[Array.prototype.indexOf()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf)  
```js
var a = [2, 9, 9]; 
a.indexOf(2); // 0 
a.indexOf(7); // -1

if (a.indexOf(7) === -1) {
  // element doesn't exist in array
}
```

#### Sorted Union
slice.call,  reduce, concat, filter, indexOf  
```js
function unite(arr1, arr2, arr3) {
  //Convert the arguments object into an array
  var args = [].slice.call(arguments);
  var newArr = args.reduce(function(arrA,arrB){
    //Apply filter to remove the duplicate elements in the array
    return arrA.concat(arrB.filter(function(item){
      return arrA.indexOf(item) === -1;
    }));
  });
  return newArr;
}

unite([1, 3, 2], [5, 2, 1, 4], [2, 1]); // [1,3,2,5,4]
```

```
var arr1 = [1, 2, 3, 6];
var arr2 = [5, 2, 1, 4];

var uniqueArr = arr1.filter(
    function(item){
      return arr2.indexOf(item) === -1;
    }
 );
console.log(uniqueArr); // [3,6]
```

Ref: [Algorithm Symmetric Difference](https://github.com/FreeCodeCamp/FreeCodeCamp/wiki/Algorithm-Symmetric-Difference)

array 移除重複
```

  function unique(arr) {
      var res = [];
      for (var i=0; i<arr.length; i++) {
          if (res.indexOf(arr[i]) === -1) {
              res.push(arr[i]);
          }
      }
      return res;
  }
```

