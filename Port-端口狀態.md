

* [列出在監聽的網路服務：](https://linux.vbird.org/linux_server/centos4/0210port_limit.php#ports_whatis)

列出網路服務的方式簡單，如下所示：
>　netstat -tunl
```
[root@linux ~]# netstat -tunl
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address       Foreign Address     State
tcp        0      0 0.0.0.0:25          0.0.0.0:*           LISTEN
tcp        0      0 :::80               :::*                LISTEN
tcp        0      0 :::22               :::*                LISTEN
tcp        0      0 :::25               :::*                LISTEN
```
上面說明了我的主機有啟動 port 25, 80, 22 等，而且觀察各連線介面，可發現這三個 port 都有對外提供連線的能力喔！


### Port 端口狀態

1、LISTENING狀態
```
FTP服務啟動後首先處於偵聽（LISTENING）狀態。
```
2、ESTABLISHED狀態
```
ESTABLISHED的意思是建立連接。表示兩臺機器正在通信。
```
3、CLOSE_WAIT
```
對方主動關閉連接或者網絡異常導致連接中斷，這時我方的狀態會變成CLOSE_WAIT 此時我方要調用close()來使得連接正確關閉
```
4、TIME_WAIT
```
我方主動調用close()斷開連接，收到對方確認後狀態變為TIME_WAIT。TCP協議規定TIME_WAIT狀態會一直持續2MSL(即兩倍的分 段最大生存期)，以此來確保舊的連接狀態不會對新連接產生影響。處於TIME_WAIT狀態的連接占用的資源不會被內核釋放，所以作為服務器，在可能的情 況下，盡量不要主動斷開連接，以減少TIME_WAIT狀態造成的資源浪費。
目前有一種避免TIME_WAIT資源浪費的方法，就是關閉socket的LINGER選項。但這種做法是TCP協議不推薦使用的，在某些情況下這個操作可能會帶來錯誤。
```
5、SYN_SENT狀態
```
SYN_SENT狀態表示請求連接，當你要訪問其它的計算機的服務時首先要發個同步信號給該端口，此時狀態為SYN_SENT，如果連接成功了就變為 ESTABLISHED，此時SYN_SENT狀態非常短暫。但如果發現SYN_SENT非常多且在向不同的機器發出，那你的機器可能中了沖擊波或震蕩波 之類的病毒了。這類病毒為了感染別的計算機，它就要掃描別的計算機，在掃描的過程中對每個要掃描的計算機都要發出了同步請求，這也是出現許多 SYN_SENT的原因。
```