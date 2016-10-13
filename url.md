[get url with content after hash](http://stackoverflow.com/questions/6778990/get-url-with-content-after-hash)  
`window.location.hash`  

`window.location.hash.substring(1)`  

```
window.location.pathname.split('/').slice(-1)[0]
```

[Last segment of URL](http://stackoverflow.com/questions/4758103/last-segment-of-url)  

```js
var url = "http://mywebsite/folder/file";
var array = url.split('/');

var lastsegment = array[array.length-1];
```