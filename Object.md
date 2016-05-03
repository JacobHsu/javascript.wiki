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
