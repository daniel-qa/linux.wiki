* 掃指定 Port

```
nmap -p 9443 localhost
```


***

* apt install nmap

* scan 本機

```
nmap 你的IP地址
```

* 查詢 domain ip 

```
host www.google.com

nslookup www.google.com
```

### Nmap 操作指令

Nmap 最基本的用法就是掃描主機是否有開機，並且開啟哪些連接埠：
```
nmap www.hinet.net
nmap 192.168.1.215
```
加上 -v 參數，會有更詳細的輸出：

### 列舉開啟服務的詳細版本
T4 為加速指令,若完全沒有設定，預設是使用 -T3 參數
```
$ nmap -sV -T4 192.168.0.1
```
### 偵測作業系統版本
如果要偵測主機的作業系統與各種服務的版本，可以加上 -A 參數：
```
nmap -A scanme.nmap.org
```
### 測試主機是否有防火牆

Nmap 可以透過 TCP ACK 掃描，偵測主機是否有啟用防火牆：
```
nmap -sA scanme.nmap.org
```
### UDP掃描(UDP　Scanning)

如果一個攻擊者尋找一個流行的UDP漏洞，比如　rpcbind漏洞或cDc　Back　Orifice。為了查出哪些端口在監聽，則進行UDP 掃描，即可知哪些端口對UDP是開放的。Nmap將發送一個O字節的UDP包到每個端口。如果主機返回端口不可達，則表示端口是關閉的。但這種方法受到時 間的限制，因為大多數的UNIX主機限制ICMP錯誤速率。幸運的是，Nmap本身檢測這種速率並自身減速，也就不會產生溢出主機的情況。
```
#　nmap　-sU　192.168.7.7

WARNING:　-sU　is　now　UDP　scan　--　for　TCP　FIN　scan　use　-sF
Starting　nmap　V.　2.12　by　Fyodor　(fyodor@dhp.com,　www.insecure.org/nmap/)
Interesting　ports　on　saturnlink.nac.net　(192.168.7.7):
Port　State　Protocol　Service
53　open　udp　domain
111　open　udp　sunrpc
123　open　udp　ntp
137　open　udp　netbios-ns
138　open　udp　netbios-dgm
177　open　udp　xdmcp
1024　open　udp　unknown

Nmap　run　completed　--　1　IP　address　(1　host　up)　scanned　in　2　seconds

```

* [常用參數](https://hackmd.io/@Not/nmapparameter)
```
-v  (view) 顯示掃描過程，會有很詳細的說明執行到哪個步驟
-A  (All) 全面系統檢測、啟用腳本檢測、掃描等

```

* Ex :外部ip網頁可以開啟, 內部網頁無法開啟

> nmap 192.168.1.217
```
PORT     STATE    SERVICE
21/tcp   open     ftp
22/tcp   open     ssh
80/tcp   filtered http
81/tcp   filtered hosts2-ns
443/tcp  filtered https
2222/tcp filtered EtherNetIP-1
3001/tcp filtered nessus
3306/tcp filtered mysql
8001/tcp filtered vcom-tunnel
8080/tcp filtered http-proxy
8088/tcp filtered radan-http
9003/tcp filtered unknown
```


filtered 的處理


[Port 端口狀態](https://github.com/daniel-qa/linux/wiki/Port-%E7%AB%AF%E5%8F%A3%E7%8B%80%E6%85%8B)

"80/tcp filtered http"
```
這意味著防火牆已阻止對該端口的訪問。防火牆不需要在服務器上，它可以在從客戶端到服務器的網絡路徑上的任何地方。在您的 iptables 規則中，您允許傳入流量到端口 80，但不清楚是否允許服務器從端口 80 發送出站回复。

發布“iptables -L”的指令可以看到所有的規則
```

























