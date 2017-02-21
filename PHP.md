```
echo "<script type='text/javascript'>
   console.info('php_Controller');
   ga('send', 'event', '$activity', 'page', '');
</script>";
```


[Passing PHP variables to JavaScript](http://second-cup-of-coffee.com/passing-php-variables-to-javascript/)  

```
$footerData['javascriptVariables'] = array(
'sheetID' => $sheetID
);
```

view
```
// Were there any variables set via PHP for use in the JavaScript?
if (!empty($javascriptVariables)) {
echo "<script type='text/javascript'>\n";
echo "var php_json_lang = " . json_encode($javascriptVariables) . "\n";
echo "</script>\n";
}
```

js
```
console.log(php_json_lang)
```

ng
```
var lang = angular.fromJson(php_json_lang);
console.log(lang)
```