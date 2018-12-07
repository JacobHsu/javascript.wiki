[Mozilla Developer Network](https://developer.mozilla.org/zh-TW/ )共享知識，成就 Open Web


# concepts

[33-js-concepts](https://github.com/leonardomso/33-js-concepts)

# Style Guide

[Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript)  [tw](https://github.com/jigsawye/javascript) 


# Hungarian notation

int `i` float `fl` boolean `b` string `s` array `a` object `o` function `fn` regular expression `re`
 

### [types](https://github.com/jigsawye/javascript#types)  
如果你需要可變動的參考，使用 `let` 代替 `var`  
> `var` 宣告可以被提升至該作用域的最頂層，但賦予的值並不會。  

```
// bad
var count = 1;
if (true) {
  count += 1;
}

// good, use the let.
let count = 1;
if (true) {
  count += 1;
}
```

將所有的 `const` 及 `let` 分組。
> 當你需要根據之前已賦值的變數來賦值給未賦值變數時相當有幫助。

```
// bad
let i;
const items = getItems();
let dragonball;
const goSportsTeam = true;
let len;

// good
const goSportsTeam = true;
const items = getItems();
let dragonball;
let i;
let length;
```

只在無效的鍵加上引號。

```
// bad
const bad = {
  'foo': 3,
  'bar': 4,
  'data-blah': 5,
};

// good
const good = {
  foo: 3,
  bar: 4,
  'data-blah': 5,
};
```

### [Whitespace](https://github.com/airbnb/javascript#comments)  
Use soft tabs set to 2 spaces.   
Place 1 space before the leading brace.   
Place 1 space before the opening parenthesis in control statements (`if, while etc.`).   



[OverAPI](http://overapi.com/javascript)  
[JavaScript: The Right Way](http://jstherightway.org/)  

Welcome to the JavaScript wiki!

JavaScript is a loosely typed dynamic-object language.  
There are six basic types of values in JavaScript: `numbers, strings, Booleans, objects, functions, and undefined values`.

HTTP請求是昂貴的 (合併Scripts提升頁面載入)  
DOM存取是昂貴的 (更新次數要少)  
CDN (內容配送網路)  


避免
--
總是用 `===` 和 `!==` 運算子來比較，可以同時比較運算式的型別跟值
(**比較變數時會隱含型別轉換** `false==0` 或`""==0`傳true)

不要使用 `new Object()` 應使用簡單而且更可靠的物件實字 `var car = {goes:"far"}`
(不需要作用域的判斷)

避免無區塊敘述 {}

http://ithelp.ithome.com.tw/question/10106611
很明顯的是方法一的作法比較優，因為程式碼較短，而且一目了然。方法一另一個優點是它不需要作用域的判斷，因為它不需要從呼叫Object()時的作用域，一路向外查詢整個作用域錬，直到找到全域的Object建構式。

如果傳遞給Object()建構式的參數是動態的，只有執行期才能知道的時候，那麼不確定性相更形增加，因為我們實不知程式在運行時所產生的物件是字串，數字或甚至是function等，徒增加編程的困擾。

所以結論就是：

不要使用 `new Object()`


應該使用較簡單，而且更可靠的物件實字替代之。



更好的方法
---

經驗法則，永遠用var宣告變數   

JSLint 不期待看到 `new Object` 請改用`{}`  
JSLint 不期待看到 `new Array`  請改用`[]`  

永遠應加上大括號並將左括號置於同一行，就算僅有一行
函式表示式總式加上分號
可重複利用的成員，例如方法，都應該放原型裡
`` Person.prototype.say = function(){
    return "I am"+this.name;
}``

Script元素(合併好)放頁面最尾端 (Script元素會阻擋網頁逐步下載)


字串轉型數值
```
Number("08") //8
```
pareseInt() 多了 解析字串


### domready VS onload  

domReady表示dom樹加載完畢執行,而不包括圖片,iframe,flash等元素,只要dom標籤加載完畢則運行;  
onload表示當頁面所有元素加載完畢後才執行,所以頁面圖片越多onload距離執行的時間越慢;  


### QA
[How to get file name without extension in file upload ?] (http://stackoverflow.com/questions/20323999/how-to-get-file-name-without-extension-in-file-upload-using-java-script)  

### void 
In many languages, void is a type that has no values. In JavaScript, void is an operator that takes an operand and returns undefined. This is not useful, and it is very confusing. Avoid void.

In most C-like languages, void is a type. In JavaScript, void is a prefix operator that always returns undefined. JSLint does not expect to see void because it is confusing and not very useful.


### hashtag

[How do I get the value after hash (#) ](http://stackoverflow.com/questions/11662693/how-do-i-get-the-value-after-hash-from-a-url-using-jquery)
url/page#:id
```js
if(window.location.hash) {
   vm.idSelected = window.location.hash.substring(1);
}
```



#Script Tags

Order is essential  
Load in parallel  
DOM 顺序即执行顺序  

CommonJS
---
CommonJS module system like browserify or webpack. 