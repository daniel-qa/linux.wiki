
* 開放8080PORT的訪問權限輸入以下指令即可。
```
sudo iptables -I INPUT -p tcp --dport 8080 -j ACCEPT
```
* 查看端口是否開放
```
iptables -L -n
```


*** 
https://linux.vbird.org/linux_server/centos4/0210port_limit.php#ports_whatis

在此同時，我們就得再來稍微複習一下，一般傳統的服務有哪幾種類型？

### stand alone 與 super daemon

我們在[鳥哥的 Linux 私房菜 -- 基礎學習篇](https://linux.vbird.org/linux_server/linux_basic)內談到， 在一般正常的 Linux 系統環境下，服務的啟動與管理主要有兩種方式：

* stand alone
```
顧名思義，stand alone 就是直接執行該服務的執行檔，讓該執行檔直接載入到記憶體當中運作， 
用這種方式來啟動可以讓該服務具有較快速回應的優點。
一般來說，這種服務的啟動 script 都會放置到 /etc/init.d/ 這個目錄底下，
所以你通常可以使用：『 /etc/init.d/sshd restart 』之類的方式來啟動這種服務；

```
* Super daemon
```
用一個超級服務作為總管，以管理一些網路服務。在 CentOS 4.x 裡面使用的則是 xinetd 這個 super daemon 啊！
這種方式啟動的網路服務雖然在回應上速度會比較慢， 
不過，可以透過 super daemon 額外提供一些控管，例如控制何時啟動、何時可以進行連線、 
那個 IP 可以連進來、是否允許同時連線等等。通常設定檔放置在 /etc/xinetd.d/ 當中，
但設定完畢後需要重新以『 /etc/init.d/xinetd restart 』重新來啟動才行！
```

關於更詳細的服務說明，請參考基礎篇的 [認識服務](https://linux.vbird.org/linux_server/linux_basic/0560daemons.php) 一文。

好，那麼如果我想要將我系統上面的 port 25 關掉的話， 那應該如何關閉呢？最簡單的作法就是先找出那個 port 25 的啟動程式喔！

```
[root@linux ~]# netstat -tnlp
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address Foreign Address State   PID/Program name
tcp        0      0 127.0.0.1:25  0.0.0.0:*       LISTEN  2030/master
tcp        0      0 :::22         :::*            LISTEN  1961/sshd
# 咦！怎麼會是 master 這個玩意兒？用 which 這個指令還找不到這個 master
# 那怎辦？沒關係，我們可以透過 locate 配合正規表示法找到這個指令的！

[root@linux ~]# locate master | grep '/master$'
/usr/libexec/postfix/master
# 嘿嘿！那個正規表示法就可以找到上述的輸出結果，然後再由 rpm 來處理！

[root@linux ~]# rpm -qf /usr/libexec/postfix/master
postfix-2.2.2-2
# 找到了！就是這個套件！所以將他關閉的方法可能就是：

[root@linux ~]# rpm -qc postfix | grep init
/etc/rc.d/init.d/postfix
[root@linux ~]# /etc/init.d/postfix stop
```
為啥這麼麻煩？不是利用 kill -9 2030 就可以刪掉該服務了嗎？ 是沒錯啦！不過，你知道該服務是做啥用的嗎？你知道將他關閉之後，你的系統會出什麼問題嗎？ 如果不知道的話，那麼利用上面的流程不就可以找出該服務套件，再利用 rpm 查詢功能， 不就能夠知道該服務的作用了