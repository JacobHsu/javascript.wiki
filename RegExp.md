[RegExp](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp)

Examples
---

```js
var pwd1 = 'ABC123AB';
var pwd2 = 'ABC1'
var regexp = /^(?=.*\d)(?=.*[a-zA-Z]).{8,}$/;

console.log( pwd1.match(regexp)); 
console.log( pwd2.match(regexp)); 
```
["ABC123AB"]  
null

```js
// return masked string
function maskify(cc) {
  return cc.replace(/(?=.{5})./g, '#');
}
```
Test.assertEquals(maskify('4556364607935616'), '############5616');



Your task is to figure out whether the Philippines is at war or not given a string of English letters. If in this string all letters of word "blue" in the exact order appear before all letters of string "red" in the exact order, than the Philippines is "FREE" and doesn't have to fight. Otherwise it is at "WAR".

```
var str= 'XCVcRebludcEXBDlXxuECVCD';
 console.log( colorOfOurFlag(str) );

function colorOfOurFlag(words) {
  console.log(words);
  
  var swords = words.toLowerCase();  
  var str =  swords.replace(/c|v/g, 'x');
  console.log(str);  
  
  var patt_red= /d/g; 
  var res, regexp;
  while(patt_red.test(str)===true) 
  {
    
    res = str.substring(0, patt_red.lastIndex);
    regexp =/r.*e.*d/;
    var res_indexOf =res.match(regexp);
    
    if(res_indexOf!=null) {
      console.log( res_indexOf.toString(), "d:" + patt_red.lastIndex );
      break;
    }
  }
  
  
  var patt_blue= /e/g; 

  while(patt_blue.test(str)===true) 
  {
    
    res = str.substring(0, patt_blue.lastIndex);
    regexp =/b.*e/;
    var blue_indexOf =res.match(regexp);
    
    if(blue_indexOf!=null) {
      console.log( blue_indexOf.toString() , "e:"+patt_blue.lastIndex );
      break;
    }
       
  }
  
  if(patt_blue.lastIndex < patt_red.lastIndex)
    return "FREE";
  else
    return "WAR";
 

}
```