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