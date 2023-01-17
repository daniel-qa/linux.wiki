# RAID

## RAID 0

https://hackmd.io/@cwhu/SkpHEAy9u

https://blog.51cto.com/u_15266039/4967648

### 事前準備
df -h
查看硬碟的掛載情形

會發現linux沒有讀取到我的SSD，這是因為還沒掛載到系統中。

可以發現有一個 sdc，所以可以猜到2個SSD分別代表 sda & sdb

透過
```
ls /dev/[sh]d*
```
可以證實我們的猜測

再用 fdisk 確認一下
```
fdisk -l /dev/sda
```
我們確定要處理的是 sda 這顆disk了
這邊主要是確認不是系統碟，或是有重要資料的硬碟，不然等等就要欲哭無淚了! 

接著開始分割，首先進入 fdisk：
```
fdisk /dev/sda
```

我們這邊主要會用到
```
d：刪除分割區
F：列出沒被分割的區域
n：新增一個新分割區
p：列出現在的分割表
w：儲存並離開
q：離開但並不儲存
```
可以看到有q這個選項，所以如果手殘的話還有得挽救

首先我們要刪掉舊的分割區，並新增一個分割區，步驟如下

按 d 以刪掉分割區，輸入1，刪掉1號分割區

再按 d 以刪掉分割區，輸入2，刪掉2號分割區

輸入 F，確認一下現在分割的情況 !

很好，都刪掉舊的了，按w儲存並離開，並執行 partprobe 以重新讀取硬碟
```
sudo partprobe
```
執行fdisk /dev/sda 重新進入fdisk，按p最後一下確認目前table有沒有問題


沒有問題之後按 n來新增分割區，按1或Enter選 1號分割區

First Sector這也直接按 Enter

接著輸入你想要多少容量的大小，就輸入 +size{K,M,G,T,P}，例如我要20G，就輸入+20GB

以上，分割區的部分大功告成~~ 

按 ENTER 會是全部容量

最後按w儲存後離開，執行 partprobe 以重新讀取硬碟

### 建立RAID區

* 把 type 改為 Linux Raid Autodetect
先進入 fdisk 中，用 t 指令，把type 改為 fd (Linux raid autodetect)

Hex 代码(输入 L 列出所有代码)：fd
已将分区“Linux raid autodetect”的类型更改为“Linux raid autodetect”

* 創建RAID 0

在/dev/md0目录下将sda与sdb1两块磁盘创建为RAID级别为0，磁盘数为2的RAID0阵列

```
 mdadm -C -v /dev/md0 -l 0 -n 2 /dev/sda1 /dev/sdb1
```
-n 指定设备数量

-l 指定RAID级别

-C 创建

-v 显示过程

查看RAID设备/dev/md0详细信息
``` 
mdadm -D /dev/md0 
```

* 查看RAID 0
```
cat /proc/mdstat    
```

***
## 問題排除
```
mdadm: cannot open /dev/sdb: No such file or directory
```

這是什麼原因呢？因爲在虛擬機中添加完硬盤後，需要重啓才能識別這些硬盤設備。

所有解決方法很簡單，重啓下服務器就行了。