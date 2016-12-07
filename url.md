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


```
<script type="text/javascript">
  location.href     // 完整的網址
  location.protocol // 協定　　　　　　 http:
  location.hostname // 伺服器名稱　　　 blog.xuite.net
  location.host     // 伺服器:埠號　　　blog.xuite.net:80
  location.port     // 埠號　　　　　　 80
  location.pathname // host之後的部份  /ahdaa/blog1/test.html?id=AD&val1=02&val2=22#achorAD
  location.search   // 含?之後所有字串　?id=AD&val1=02&val2=22#achorAD
  location.hash     // 含#之後所有字串　#achorAD(通常用於錨點)
</script>
```

`location.search.substring(1).split("&")`  

`window.location = "/user/page";  `
`window.location.pathname.split('/').slice(-1)[0];`