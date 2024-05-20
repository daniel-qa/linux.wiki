# log 管理

**Linux 系統默認安裝 logrotate 工具**，它默認的配置文件在：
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

如果僅設定保留三個日誌（即輪轉 3 次）的話，那麼執行第三次時，則 messages.3 這個檔案就會被刪除，並由後面的較新的保存日誌所取代！**也就是會保存最新的幾個日誌**。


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


