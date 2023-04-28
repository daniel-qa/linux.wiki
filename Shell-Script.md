* 日期字串處理
```
#!/bin/bash

now="$(date +'%m%d')"
echo "$now"
ver=$now"rc"
echo $ver

```
> 輸出
```
0428
0428rc
```




* 取得變數 type
```  
type my_var
```  