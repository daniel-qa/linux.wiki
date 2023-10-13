* 日期字串處理
```
#!/bin/bash

#now="$(date +'%m%d')"
now="$(date +'%m%d-%H%M')"

echo $now
ver=$now-rc
echo $ver
```


> 輸出
```
#0428
1013-1511-rc
```




* 取得變數 type
```  
type my_var
```  