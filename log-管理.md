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

* 日誌究竟輪換幾次，這個是根據配置文件中的 **dateext** 參數來判定的。

看下 logrotate.conf 配置：

```
# cat /etc/logrotate.conf
# 底下的設定是 "logrotate 的默認值" ，如果別的文件設定了其他的值，
# 就會以其它文件的設定爲主
weekly          //默認每一週執行一次rotate輪轉工作
rotate 4       //保留多少個日誌文件(輪轉幾次).默認保留四個.就是指定日誌文件刪除之前輪轉的次數，0 指沒有備份
create         //自動創建新的日誌文件，新的日誌文件具有和原來的文件相同的權限；因爲日誌被改名,因此要創建一個新的來繼續存儲之前的日誌
dateext       //這個參數很重要！就是切割後的日誌文件以當前日期爲格式結尾，如xxx.log-20131216這樣,如果註釋掉,切割出來是按數字遞增,即前面說的 xxx.log-1這種格式
compress      //是否通過gzip壓縮轉儲以後的日誌文件，如xxx.log-20131216.gz ；如果不需要壓縮，註釋掉就行

include /etc/logrotate.d
# 將 /etc/logrotate.d/ 目錄中的所有文件都加載進來

/var/log/wtmp {                 //僅針對 /var/log/wtmp 所設定的參數
monthly                    //每月一次切割,取代默認的一週
minsize 1M              //文件大小超過 1M 後纔會切割
create 0664 root utmp            //指定新建的日誌文件權限以及所屬用戶和組
rotate 1                    //只保留一個日誌.
}
# 這個 wtmp 可記錄用戶登錄系統及系統重啓的時間
# 因爲有 minsize 的參數，因此不見得每個月一定會執行一次喔.要看文件大小。
```
