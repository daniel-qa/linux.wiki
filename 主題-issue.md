# 主題 issue

## [清理空間](https://github.com/daniel-qa/linux/wiki/%E6%B8%85%E7%90%86%E7%A9%BA%E9%96%93)

* 统计下根目录下大小上G的文件目录

```
cd /root

du -sh * |grep G 
```

```
sudo apt clean


sudo apt autoremove


sudo rm -rf /tmp/*
```

* to clean up an old crash dump
```
sudo rm -i /var/crash/*.crash  
```

* Ubuntu 中的系统日志文件通常位于 /var/log 目录下。你可以使用以下命令来清理这些日志文件：

```
sudo rm /var/log/*.log
```

> /var/log 下的資料是可以清除的，但建議使用 log 管理工具，比較安全。

```
sudo rm -rf /var/log/*
```
* 检查大文件：使用du命令检查哪些文件或目录占用了大量空间，然后根据需要删除或移动它们。例如，要查找当前目录下最大的10个文件，你可以执行以下命令：

```
du -ah . | sort -rh | head -10
```
* 清理 lampp 的 log
```
/web/adas/lampp/logs

sudo rm -rf /xampp/logs/*
```

* [**清理 laradocker 的空間**](https://github.com/daniel-qa/Laradock/wiki/%E4%B8%BB%E9%A1%8C#%E6%B8%85%E9%99%A4%E7%A9%BA%E9%96%93)

* [**清理舊的内核**](https://github.com/daniel-qa/linux/wiki/%E6%B8%85%E7%90%86%E8%88%8A%E7%9A%84%E5%85%A7%E6%A0%B8)

## [log 管理](https://github.com/daniel-qa/linux/wiki/log-%E7%AE%A1%E7%90%86) 

## MySQL 資料清理

檢查並釋出inode
確保有足夠的可用inode。 要執行此操作，請執行以下命令：

```
df -i
```

輸出將與以下內容類似：

```
Filesystem Inodes   Used   Free Use% Mounted on
/dev/nvme2n1 655360    1695  653665    1% /data/mysql
```

* 檢查使用%是否低於70%。 Inode會與檔案相關聯。 如果您從分割區移除檔案，將會釋放inode。

檢查並釋放儲存空間

檢查可用的儲存空間。 針對此專案，請執行：

```
df -k
```

輸出將類似於以下內容：

```
Size Used Avail Use% Mounted on·
50G 49G 95M 100% /data/mysql
```

如果「使用%」大於70%，您需要採取行動來釋放/新增一些空間。

- 檢查大型 ibtmp1 檔案

檢查大型 ibtmp1 檔案於 /data/mysql 每個節點的表格空間：此檔案是暫存表格的表格空間。 如果有產生臨時表格的錯誤查詢，則會包含在 ibtmp1 檔案。 只有在重新啟動資料庫時，才會移除此檔案。 如果它正在佔用所有可用的空間，則必須重新啟動資料庫。 如果存在錯誤的查詢，則會重新建立它。

