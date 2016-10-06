[palindrome](http://www.w3cplus.com/javascript/palindrome-check-in-javascript.html)  

```
function palindrome(str) {
  var re = /[\W_]/g; //or var re = /[^A-Za-z0-9]/g;
  var lowRegStr = str.replace(re,'').toLowerCase(); 
  var reverseStr = lowRegStr.split('').reverse().join('');

  return reverseStr === lowRegStr;
  
}
```