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

關於更詳細的服務說明，請參考基礎篇的 [認識服務](https://linux.vbird.org/linux_server/linux_basic/0560daemons.php) 一文， 鳥哥在這裡不再贅述。好，那麼如果我想要將我系統上面的 port 25 關掉的話， 那應該如何關閉呢？最簡單的作法就是先找出那個 port 25 的啟動程式喔！