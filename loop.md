> Don't Repeat Yourself

`// break jumps out of the loop`  
`// continue moves back to the top`  

Style Guide
---
不要使用迭代器。更好的做法是使用 JavaScript 的高階函式，像是 `map()` 及 `reduce()`，替代如 `for-of` 的迴圈語法。
> 處理純函式的回傳值讓程式碼更易讀，勝過它所造成的函式副作用。

```
const numbers = [1, 2, 3, 4, 5];

// bad
let sum = 0;
for (let num of numbers) {
  sum += num;
}

sum === 15;

// good
let sum = 0;
numbers.forEach(num => sum += num);
sum === 15;

// best (使用 javascript 的高階函式)
const sum = numbers.reduce((total, num) => total + num, 0);
sum === 15;
```
`array.reduce(function(total,currentValue,currentIndex,arr),initialValue)`    
`reduce()`方法會由左至右的為陣列中的每個元素呼叫一次回呼函式，並將回呼函式的傳回值當作下一次呼叫回呼函式的參數傳入。  
[Sum all the values of an array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/Reduce)  
```
var total = [0, 1, 2, 3].reduce(function(a, b) {
  return a + b;
}, 0);
// total == 6
```

```
var total = [ 0, 1, 2, 3 ].reduce( ( a, b) => a + b, 0 );
```

[JavaScript Array reduce() Method](http://www.w3schools.com/jsref/jsref_reduce.asp)  
```
var numbers = [65, 44, 12, 4];

function getSum(total, num) {
    return total + num;
}
function myFunction(item) {
    document.getElementById("demo").innerHTML = numbers.reduce(getSum);
}

```

```
  for (let i = 1; i <= 6; i++){
    tmpList.push({
      text: 'Item ' + i,
      value: i
    });
  }
```

```
  var total = [  1, 2, 3, 4, 5, 6 ].reduce( 
    (i) => tmpList.push({
        text: 'Item ' + i,
        value: i
      }), 1 );
```

Array.prototype.map()

`arr.map(callback[, thisArg])`  
```
var numbers = [1, 4, 9];
var doubles = numbers.map(function(num) {
  return num * 2;
});
// doubles is now [2, 8, 18]. numbers is still [1, 4, 9]
```
有經過直譯器的最佳化，在執行時很接近C程式碼跑得速度，而for loop沒有經過最佳化  
```
  var total = [  1, 2, 3, 4, 5, 6 ].map( 
    (i) => tmpList.push({
        text: 'Item ' + i,
        value: i
      }) );
```