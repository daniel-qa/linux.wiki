# 主題 issue

## 清理空間

```
sudo apt clean


sudo apt autoremove


sudo rm -rf /tmp/*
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


## log 管理 [#](https://www.readfog.com/a/1643152274133979136)

Linux 系統默認安裝 logrotate 工具，它默認的配置文件在：
```
/etc/logrotate.conf
/etc/logrotate.d/
```

**logrotate.conf 才主要的配置文件，logrotate.d 是一個目錄，該目錄裏的所有文件都會被主動的讀入 / etc/logrotate.conf 中執行**。

Logrotate 是基於 **CRON** 來運行的，其腳本是 **/etc/cron.daily/logrotate**，**日誌輪轉是系統自動完成的**。

實際運行時，Logrotate 會調用配置文件 /etc/logrotate.conf。可以在 /etc/logrotate.d 目錄裏放置自定義好的配置文件，用來覆蓋 Logrotate 的缺省值。


* 切割介紹

比如以系統日誌 / var/log/message 做切割來簡單說明下：

第一次執行完 rotate(輪轉) 之後，原本的 messages 會變成 messages.1，而且會製造一個空的 messages 給系統來儲存日誌；

第二次執行之後，messages.1 會變成 messages.2，而 messages 會變成 messages.1，又造成一個空的 messages 來儲存日誌！

如果僅設定保留三個日誌（即輪轉 3 次）的話，那麼執行第三次時，則 messages.3 這個檔案就會被刪除，並由後面的較新的保存日誌所取代！也就是會保存最新的幾個日誌。


**示例：使用 logrotate 配置文件**

假设我们要配置 **/var/log/messages** 文件使用 logrotate，可以创建或编辑一个配置文件 **/etc/logrotate.d/messages**，内容如下：
```
/var/log/messages {
    daily
    rotate 7
    compress
    delaycompress
    missingok
    notifempty
    create 640 root adm
}
```
此配置将使 /var/log/messages 文件每天轮换一次，保留最近7天的日志文件，并压缩旧的日志文件。

> 定期使用如 logrotate 之类的工具来自动管理日志文件是一个不错的选择。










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

