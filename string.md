Style Guide
---

在開頭的宣告進行強制型別轉換
```
/ => this.reviewScore = 9;

// bad
const totalScore = this.reviewScore + '';

// good
const totalScore = String(this.reviewScore);
```

字串請使用單引號 `''`  
注意：過度的長字串連接可能會影響效能。
```

// bad
const errorMessage = 'This is a super long error that was thrown because \
of Batman. When you stop to think about how Batman had anything to do \
with this, you would get nowhere fast.';

// good
const errorMessage = 'This is a super long error that was thrown because ' +
  'of Batman. When you stop to think about how Batman had anything to do ' +
  'with this, you would get nowhere fast.';
```
程式方式建構字串時，請使用模板字串而不是字串連接。
```
// bad
function sayHi(name) {
  return 'How are you, ' + name + '?';
}
// good
function sayHi(name) {
  return `How are you, ${name}?`;
}
```


/**/YAHOO.Finance.CurrencyConverter.addConversionRates({
"list" : { 
"meta" : { 
"type" : "resource-list",
"start" : 0,
"count" : 0
},
"resources" : [ 
]
}
}
);

http://finance.yahoo.com/connection/currency-converter-cache?date= 201x0x0x
```
         var remove_end = data.indexOf("addConversionRates") +"addConversionRates".length;
         var str = data.substr(remove_end);
         str = str.substr(1); //remove'('
         var data_json= str.substring(0,str.length-3);//remove ');'
         console.log(data_json);

```

{
"list" : { 
"meta" : { 
"type" : "resource-list",
"start" : 0,
"count" : 0
},
"resources" : [ 
]
}
}



### 為什麼objeect-to-number 一個空陣列會變數字0

物件轉字串 依序找方法 tostring() ->valueOf()->TypeError   
物件轉數字 依序找方法 valueOf() -> tostring()->TypeError   
空陣列被轉成空字串 空字串轉成數字0  



+運算元 是字串運算元串接 加法只在兩個運算元都不像字串執行



## [Truncate a string](https://github.com/FreeCodeCamp/FreeCodeCamp/wiki/Algorithm-Truncate-A-String)  
> 如果字符串的長度比指定的參數num長，則把多餘的部分用`...`來表示  

```
function truncate(str, num) {
  // Clear out that junk in your trunk
  if (str.length <= num)
    return str;
  else
    return str.slice(0, num > 3 ? num - 3 : num) + '...';
}
```

[Convert integer into its character equivalent in Javascript](http://stackoverflow.com/questions/3145030/convert-integer-into-its-character-equivalent-in-javascript)  
`var chr = String.fromCharCode(97 + n); // where n is 0, 1, 2 ...`


str.split('').map  
```
function fearNotLetter(str) {
  var compare = str.charCodeAt(0), missing;

  str.split('').map(function(letter,index) {
      console.log(letter,index); // "a" 0 "b" 1 "c" 2 "e" 3
  });

  return missing;
}             
```                

// test here
fearNotLetter("abce");




## Spinal Tap Case
```
function spinalCase(str) {
  // --David St. Hubbins
  return str.toLowerCase().split(/(?:_| )+/).join('-');
}

spinalCase('This Is Spinal Tap'); // "this-is-spinal-tap"
```

`str.replace(/([a-z])([A-Z])/g, '$1 $2');` //ThisIs -> This is