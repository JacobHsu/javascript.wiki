只在無效的鍵加上引號。
> 主觀上更容易閱讀。它會改善語法高亮，也能讓多數的 JS 引擎更容易最佳化。  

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

 使用點 `. `來存取屬性。

```
const luke = {
  jedi: true,
  age: 28,
};

// bad
const isJedi = luke['jedi'];

// good
const isJedi = luke.jedi;
```

需要帶參數存取屬性時請使用中括號 `[]`

```
const luke = {
  jedi: true,
  age: 28,
};

function getProp(prop) {
  return luke[prop];
}

const isJedi = getProp('jedi');

```

增加結尾的逗號：別懷疑
> 這會讓 Git 的差異列表更乾淨。另外，Babel 轉譯器也會刪除結尾多餘的逗號

```
// bad - 不含多餘逗號的 git 差異列表
const hero = {
     firstName: 'Florence',
-    lastName: 'Nightingale'
+    lastName: 'Nightingale',
+    inventorOf: ['coxcomb graph', 'modern nursing']
};

// good - 包含多餘逗號的 git 差異列表
const hero = {
     firstName: 'Florence',
     lastName: 'Nightingale',
+    inventorOf: ['coxcomb chart', 'modern nursing'],
};

// bad
const hero = {
  firstName: 'Dana',
  lastName: 'Scully'
};

const heroes = [
  'Batman',
  'Superman'
];

// good
const hero = {
  firstName: 'Dana',
  lastName: 'Scully',
};

const heroes = [
  'Batman',
  'Superman',
];
```



[JavaScript 創建對像模式與最佳實踐](http://www.codeceo.com/article/javascript-object-creation.html)  

對象字面量 缺點：缺乏批量創建同類型對象的方法  
工廠函數 缺點：它會導致內存膨脹  
原型鏈 缺點：會導致重複  
ES5 類 缺點：冗長又難看 實現繼承的時候會更冗長更難看  
ES6 類 新語法來實現上述功能要簡潔得多  

class語法大約比返回字面量的工廠函數快3倍。  



Object.prototype 是少數沒有原型的物件，它沒有繼承任何特性。(原型鏈乾淨)

`console.log('xxx',odata); //[Object Object]`  
`console.log('oData); //{ acttion: 'dosomething' }`  

[Is an Object Empty?](https://bencollier.net/2011/04/javascript-is-an-object-empty/)  
```
var obj = {};
Object.getOwnPropertyNames(obj).length === 0; //true
 
obj = {'not' : 'empty'};
Object.getOwnPropertyNames(obj).length === 0; //false
```

sort by key   
```
result = { word: 'page', index: 5};
result = { word: 'action', index: 4};
```

```
  JSON.parse(jData, function(k, v) {

    var result =  translate(k, v);
    if(result){
      console.log(k,v,result);
      aMsg[result.index] = result.word;
    }
  });
```
```
aMsg = [4: " action", 5: " page"];
var sentence = aMsg.join(" ");
```
action pageNo


靜態方法與實體方法
---
```
var Gadget = function(){}
//一個靜態方法
Gadget.isShiny = function(){
    return "you bet";
};
//加在原型的一般方法
Gadget.prototype.setPrice = function(price){
    this.price = price;
}
//呼叫一個靜態方法
Gadget.isShiny(); //"you bet"
//建立一個實體然後呼叫
var iphone = new  Gadget();
iphone.setPrice(500);
```
試圖用靜態方法呼叫實體方法不行
```
typeof Gadget.setPrice;//"undefined"
typeof iphone.isShiny; //"undefined"
```


# 參數傳遞中值和引用

在js函數傳遞中，當基本類型（`number, string, boolean, null, undefined, symbol`）變量作為參數傳遞時，函數內部對參數的任何操作都不會改變變量的值。

當`object`類型變量作為參數傳遞時，函數內部對參數的操作會影響變量的值，除非函數內部對參數重新賦值（任何類型的值）。

```
var obj = {};
obj.inner = 10;

var num = 10;

function passingobject(myobj){
  myobj.inner  = 1 + myobj.inner ; 
}

function passingvalue(myvalue){
  myvalue = myvalue + 1;
}

console.log("before num = " + num);  // before num = 10
passingvalue(num);
console.log("after num = " + num);  // after num = 10

console.log("before obj.inner = " + obj.inner); // before obj.inner = 10
passingobject(obj); // after obj.inner = 11
console.log("after obj.inner = " + obj.inner);
```


Array
===

Object.keys()

```js
var arr = ['a', 'b', 'c'];
console.log(Object.keys(arr)); // console: ['0', '1', '2']

// array like object
var obj = { 0: 'a', 1: 'b', 2: 'c' };
console.log(Object.keys(obj)); // console: ['0', '1', '2']
```