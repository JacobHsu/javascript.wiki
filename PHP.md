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
echo "var php_variables = " . json_encode($javascriptVariables) . "\n";
echo "</script>\n";
}
```

js
```
console.log(php_variables)
```