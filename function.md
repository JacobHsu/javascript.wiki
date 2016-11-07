> define your functions before you call them.

記住`『函數對於外部狀態的依賴是造成系統複雜性大大提高的主要原因』`以及`『讓函數盡可能地純淨』`

使用駝峰式大小寫命名物件，函式及實例
```
// bad
const OBJEcttsssss = {};
const this_is_my_object = {};
function c() {}

// good
const thisIsMyObject = {};
function thisIsMyFunction() {}
```

使用帕斯卡命名法來命名建構子或類別。
```
// bad
function user(options) {
  this.name = options.name;
}

const bad = new user({
  name: 'nope',
});

// good
class User {
  constructor(options) {
    this.name = options.name;
  }
}

const good = new User({
  name: 'yup',
});
```

請別儲存 this 為參考。請使用箭頭函式或是 Function

```
// bad
function foo() {
  const self = this;
  return function () {
    console.log(self);
  };
}

// bad
function foo() {
  const that = this;
  return function () {
    console.log(that);
  };
}

// good
function foo() {
  return () => {
    console.log(this);
  };
}
```

使用函式宣告而不是函式表達式。

函式宣告自身都會被提升，而函式表達式則只有參考會被提升。
```
// bad
const foo = function () {
};

// good
function foo() {
}
```

使用預設參數的語法，而不是變動函式的參數。

```
// really bad
function handleThings(opts) {
  // 不！我們不該變動函式的參數。
  // Double bad: 如果 opt 是 false ，那們它就會被設定為一個物件，
  // 或許你想要這麼做，但是這樣可能會造成一些 Bug。
  opts = opts || {};
  // ...
}

// good
function handleThings(opts = {}) {
  // ...
}
```
永遠將預設參數放置於最後。

```
// bad
function handleThings(opts = {}, name) {
  // ...
}

// good
function handleThings(name, opts = {}) {
  // ...
}
```
在函式的標示後放置空格。一致性較好

```
// bad
const f = function(){};
const g = function (){};
const h = function() {};

// good
const x = function () {};
const y = function a() {};
```

切勿重新賦值給參數
> 將參數重新賦值可能導致意外的行為

```
// bad
  function f1(a) {
    a = 1;
  }

  function f2(a) {
    if (!a) { a = 1; }
  }

  // good
  function f3(a) {
    const b = a || 1;
  }

  function f4(a = 1) {
  }
```


你必須使用函式表達式（或傳遞一個匿名函式）時，請使用箭頭函式的符號。

```
// bad
[1, 2, 3].map(function (x) {
  const y = x + 1;
  return x * y;
});

// good
[1, 2, 3].map((x) => {
  const y = x + 1;
  return x * y;
});
```

如果表達式跨了多行，請將它們包在括號中增加可讀性。
```
// bad
[1, 2, 3].map(number => 'As time went by, the string containing the ' +
  `${number} became much longer. So we needed to break it over multiple ` +
  'lines.'
);

// good
[1, 2, 3].map(number => (
  `As time went by, the string containing the ${number} became much ` +
  'longer. So we needed to break it over multiple lines.'
));
```


嚴格模式
```
function my(){
    'use strict'
}
```

匿名函式
```
var add = function(a,b){
    return a+b;
};
```
具名函式

```
var add = function add(a,b){
    return a+b;
};
```

立即函式

提供初始階段後便不再需要的一次性工作
```
(function(){
    var day =['Sun','Mon','Tue'],
    today = new Date();
}())'
```
如果沒有包在立即函式，那麼變數day today會變全域變數 在初始後殘留
不應傳遞太多參數給立即函式
優點 幫助你將一堆運算子包裝起來，又不必留下任何全域變數

設定值物件
```
var conf = {
    username:"jacob",
    first:"Hsu",
    last:"Jacob"
};
addPerson(conf);
```
currying化 用現有函式加上部分參數產生新的函式
currying時機 呼叫某函數 傳入大多數參數相同
可以用部分應用的方式，傳送一些參數給函式，並動態產生新的函式
新的函式幫保留重複的參數

```
function add(x,y){
 return x+y;
}
//curry 此函式，可以得到一個新的
var newadd = shonfinkelize(add,5);
newadd(4); //9
```

#函數聲明 VS 函數表達式
```
function add(a,b)
console.log(num) //result
function add(a,b) {} //函數聲明 前方可以調用

```
```
var add
console.log(num) // error
var add = function(a,b){};// 函數表達式
```

通過一個”()”來將聲明變成一個表達式
```
function abc() {
  var a,b;
}
abc();

//通過()直接調用前面的表達式，因此函數可以不必寫名字；
(function (){
  var a,b;
})(); 
```

作用域 聲明寫在for裡面和外面其實是沒有差別的
```
(function(){//變函數表達式 而非函數聲明
	var a,b; //變局部變量
})();

!function() { //變函數表達式 而非函數聲明
  var a,b; //變局部變量
}();
```




纯函数
---
> 數學上，函數 f 的概念就是，對於輸入 x 產生一個輸出 `y = f(x)`。這便是一種最簡單的純函數。純函數的定義是，對於相同的輸入，永遠會得到相同的輸出，而且沒有任何可觀察的副作用，也不依賴外部環境的狀態。

如在Javascript中對於數組的操作，有些是純的`Array.slice`，有些就不是純的`Array.splice`：
The `slice()` method returns a shallow copy of a portion of an array into a new array object.
The `splice()` method changes the content of an array by removing existing elements and/or adding new elements.

```
var arr = [1,2,3,4,5];

// Array.slice是純函數，因為它沒有副作用，對於固定的輸入，輸出總是固定的
// 很函數式
arr.slice(0,3);
//=> [1,2,3]
arr.slice(0,3);
//=> [1,2,3]

// Array.slice是不純的,它有副作用,對於固定的輸入,輸出不是固定的
// 這不函數式
arr.splice(0,3);
//=> [1,2,3]
arr.splice(0,3);
//=> [4,5]
arr.splice(0,3);
//=> []
```

為什麼函數式編程會排斥不純的函數呢？
> 在不純的版本中，checkage 這個函數的行為不僅取決於輸入的參數 age，還取決於一個外部的變量 min，換句話說，這個函數的行為需要由外部的系統環境決定。對於大型系統來說，這種對於外部狀態的依賴是造成系統複雜性大大提高的主要原因。
 
```
//不纯的 系統複雜性大大提高
var min = 18;
var checkage = age => age > min; // function checkage (age) { return age > min }

//纯的 擴展性比較差 curry可解
var checkage = age => age > 18; // function checkage (age) { return age > 18 }
```

[優點] 純函數不僅可以有效降低系統的複雜度，還有可緩存性：

```
import _ from 'lodash';
var sin = _.memorize(x => Math.sin(x));

//第一次計算的時候會稍慢一點
var a = sin(1);

//第二次有了緩存，速度極快
var b = sin(1);
```

curry
---
> 上例純的 checkage 把關鍵數字 18 硬編碼在函數內部，擴展性比較差，我們可以柯里化用優雅的函數式解決這種問題。

函數柯里化(`curry`)的定義很簡單:傳遞給函數一部分參數來調用它,讓它返回一個函數去處理剩下的參數。
比如對於加法函數 `var add = (x, y) =>　x + y` ，我們可以這樣進行curry：
```
//比較容易讀懂的ES5寫法
var add = function(x){
    return function(y){
        return x + y
    }
}

//ES6寫法，也是比較正統的函數式寫法
var add = x => (y => x + y);

var add2 = add(2);
var add200 = add(200);

add2(2); // =>4
add200(50); // =>250
```

```
var checkage = min => (age => age > min); 
var checkage = function(min){
    return function(age){
        return age > min
    }
}

var checkage18 = checkage(18); // age => age > min
console.log( checkage18(20) ); // =>true 20>18
```

以上利用了柯里化解決純函數擴展性較差的問題  
事實上柯里化是一種“預加載”函數的方法，通過傳遞較少的參數`只傳age不需傳min`，得到一個已經記住了這些參數的新函數`checkage18`，某種意義上講，這是一種對參數的“緩存”
