## [系統相關](https://github.com/daniel-qa/linux/wiki/%E7%B3%BB%E7%B5%B1%E7%9B%B8%E9%97%9C)
## [Shell Script](https://github.com/daniel-qa/linux/tree/master/shell)

## [網路](https://github.com/daniel-qa/linux/wiki/%E7%B6%B2%E8%B7%AF) [#](https://linux.vbird.org/linux_server/centos6/0140networkcommand.php)

* nmap 
```
nmap www.hinet.net

# 詳細
nmap -v www.hinet.net  

```

* 偵測主機名稱與 IP 對應： host, nslookup
```
可以使用以下5 個命令來完成此操作。

host 命令：它是用於執行DNS 查詢的簡單程序。
nslookup 命令：它用於查詢互聯網域名服務器。
```
> ex
```
host http://sokrates-rc.teammodel.net/

```
* 查路由
```
範例一：單純的觀察路由狀態
route -n
```

* 網路參數綜合指令： ip
```
ip 是個指令喔！並不是那個 TCP/IP 的 IP 啦！這個 ip 指令的功能可多了！基本上，他就是整合了 ifconfig 與 route 這兩個指令囉～
不過， ip 可以達成的功能卻又多更多！
真是個相當厲害的指令。如果你有興趣的話，請自行 vi /sbin/ifup ，就知道整個 ifup 就是利用 ip 這個指令來達成的。
```

* 關於裝置介面 (device) 的相關設定： ip link
> 範例一：顯示出所有的介面資訊
```
ip link show

ip -s link show eth0
```

## 檔案處理

* Cat 新增檔案
```
cat>> filename << EOF
```
* Ex
```
cat >> 123.txt  << EOF
abc
test
EOF
```
* 多行檔案
```
RUN echo "#!/bin/bash" >> /start.sh && \
    echo "service nginx start" >> /start.sh && \
    echo "/bin/bash" >> /start.sh
```

```
RUN echo "# Virtualenvwrapper configuration." >> /home/docker/.bashrc && \
    echo "export WORKON_HOME=\$HOME/.virtualenvs" >> /home/docker/.bashrc && \
    echo "export PROJECT_HOME=\$HOME/Devel" >> /home/docker/.bashrc && \
    echo "source /usr/local/bin/virtualenvwrapper.sh" >> /home/docker/.bashrc
```
