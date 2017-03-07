[palindrome](http://www.w3cplus.com/javascript/palindrome-check-in-javascript.html)  

```
function palindrome(str) {
  var re = /[\W_]/g; //or var re = /[^A-Za-z0-9]/g;
  var lowRegStr = str.replace(re,'').toLowerCase(); 
  var reverseStr = lowRegStr.split('').reverse().join('');

  return reverseStr === lowRegStr;
}
```

[Title Case a Sentence](https://medium.freecodecamp.com/three-ways-to-title-case-a-sentence-in-javascript-676a9175eb27#.ge2hfif8t)  
```
function titleCase(str) {
  return str.toLowerCase().split(' ').map(function(word) {
    return word.replace(word[0], word[0].toUpperCase());
  }).join(' ');
}
titleCase("I'm a little tea pot");
```


凱撒密碼 [Caesar cipher](https://github.com/FreeCodeCamp/FreeCodeCamp/wiki/Algorithm-Caesars-Cipher)，移位密碼  
:rocket:  [Run Code](https://repl.it/CLjU/38)  



# [Binary Agents](https://github.com/FreeCodeCamp/FreeCodeCamp/wiki/Algorithm-Binary-Agents)

```
function binaryAgent(str) {
  var biString = str.split(' ');
  var uniString =[];
  for(i=0;i < biString.length;i++){
   uniString.push(String.fromCharCode(parseInt(biString[i], 2)));
  }
  return uniString.join('');
}
```

```
function binaryAgent(str) {
  var uniString =  str.split(' ').map( function(char){ return String.fromCharCode( parseInt(char, 2)); } ) ;
  return uniString.join('');
}
```

[Array.prototype.sort()](https://developer.mozilla.org/zh-TW/docs/Web/JavaScript/Reference/Global_Objects/Array/sort)   
:rocket:[Algorithm Inventory Update](https://github.com/freeCodeCamp/freeCodeCamp/wiki/Algorithm-Inventory-Update)   
```
var curInv = [
    [1, "Hair Pin"],
    [5, "Microphone"]
];
    // 按貨物名稱的字母順序排列  比較函數
    arr1.sort(function(currItem, nextItem) {
     //Ternary function to avoid using if else 
     return currItem[1] > nextItem[1] ? 1 : -1;
    });
```
