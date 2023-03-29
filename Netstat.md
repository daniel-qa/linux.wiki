# Netstat
* 常用參數
```
-ano
–a:顯示目前電腦中所有處於監聽狀態的TCP/UDP port ，且會持續補捉狀態，直到Ctrl + C 結束為止。
–n: 列出即時的TCP/UDP Port有state狀態的活動，但不會持續補捉，這是與netstat的唯一差別。
-o : 顯示 ID 編號(PID).你能夠找到應用程式的程序的PID資訊，在 windows 的工作管理員。通常和 -a, -n, and -p 混合使用.
```

* 僅列出 TCP 的連接埠：
```
netstat -at
```
* 僅列出 UDP 的連接埠：
```
netstat -au
```
* 列出 Listening 狀態的連接埠
列出所有 listening 狀態的連接埠：
```
netstat -l
```
* 列出所有 listening 狀態的 TCP 連接埠：
```
netstat -lt
```

## 顯示使用網路的行程

加上 -p 這個參數之後，可以顯示每個網路連接埠是被哪一個程式所使用，例如查看所有使用 TCP 連線的程式：
```
netstat -pt
```
如果用一般使用者的權限執行 netstat 時，就只能查看屬於自己的行程，若要查看所有的行程，就要使用管理者權限：
```
sudo netstat -pt
```
我們可以配合 grep 找出特定程式所使用的連接埠：
```
netstat -ap | grep ssh
```