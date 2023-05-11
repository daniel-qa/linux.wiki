
### bwlimit 

rsync 提供了 --bwlimit 參數，用於限制傳輸速率。你可以使用該參數來指定頻寬的上限，以每秒傳輸的位元組數（Bytes per Second）為單位。以下是設定頻寬傳輸速率的示例命令：

```
rsync --bwlimit=1000 source_directory/ destination_directory/
```
在上面的命令中，--bwlimit=1000 將限制 rsync 的傳輸速率為每秒 1000 個位元組。你可以根據需要調整這個值。

透過設定適當的傳輸速率，你可以限制 rsync 對 NAS 的 I/O 需求，以防止其超過 NAS 的處理能力。這對於在高負載情況下進行大量資料傳輸非常有用。