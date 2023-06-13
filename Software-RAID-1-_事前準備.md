Software RAID 1 _事前準備 [#](https://hackmd.io/@cwhu/SkpHEAy9u)

## 建立硬碟分區 ( Disk partition)

* 格式化整顆硬碟(Disk)，為一個磁碟分區(partition)

> 使用以下命令打开磁盘分区工具（例如 **gdisk**）：
```
sudo gdisk /dev/sdX
```
创建新分区：在 gdisk 提示符下，使用 n 命令创建新分区：
```
Command (? for help): n
```

**设置分区号码**：选择分区号码，默认为 1。按 Enter 键继续。

**设置分区类型代码**：选择适当的分区类型代码。如果你**想将整个硬盘用作单个分区**，可以使用代码 **8300**，表示 Linux 文件系统。按 Enter 键继续。

保存并退出：使用 w 命令保存并退出 gdisk：
```
Command (? for help): w
```

格式化分区：分区创建完成后，你需要使用适当的文件系统对其进行格式化。例如，要使用 ext4 文件系统，可以运行以下命令：
```
sudo mkfs.ext4 /dev/sdX1
```

P.S 關於 8T 的容量限制
```
* 關於 8T 的容量限制: 不能用 DOS format，要用 GUID Format ( gdisk 可處理 8T，fdisk 不能超過2T)

 超过 2 TiB 的硬盘，你需要使用 GPT 分区表格式

The size of this disk is 7.3 TiB (8001563222016 bytes). 
DOS partition table format cannot be used on drives for volumes larger than 2199023255040 bytes
 for 512-byte sectors. 
Use GUID partition table format (GPT).

```



**一般用 gdisk 就好**

下面 fdisk 參考用

***

* 事前準備

```
# 查看硬碟的掛載情形
df -h
```
會發現linux沒有讀取到SSD，這是因為還沒掛載到系統中。

可以發現有一個 sdc，所以可以猜到2個SSD分別代表 sda & sdb

透過
```
ls /dev/[sh]d*
```
可以證實我們的猜測
```
root@ies:/home/ies# ls /dev/[sh]d*
/dev/sda  /dev/sdb  /dev/sdc
```
再用 fdisk 確認一下
```
root@ies:/home/ies# fdisk -l /dev/sda
Disk /dev/sda: 7.28 TiB, 8001563222016 bytes, 15628053168 sectors
Disk model: TOSHIBA HDWT380
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 4096 bytes
I/O size (minimum/optimal): 4096 bytes / 4096 bytes
```
很好，我們確定要處理的是 sda 這顆disk了
這邊主要是確認不是系統碟，或是有重要資料的硬碟，不然等等就要欲哭無淚了!

接著開始分割，首先進入 fdisk：
```
fdisk /dev/sda
```
會看到很多可以下的指令

我們這邊主要會用到
```
d：刪除分割區
F：列出沒被分割的區域
n：新增一個新分割區
p：列出現在的分割表
w：儲存並離開
q：離開但並不儲存
```
可以看到有q這個選項，所以如果手殘的話還有得挽救哈

首先我們要**刪掉舊的分割區，並新增一個分割區**，步驟如下

按 d 以刪掉分割區，輸入1，刪掉1號分割區

再按 d 以刪掉分割區，輸入2，刪掉2號分割區

輸入 F，確認一下現在分割的情況 !

```
Command (m for help): F
Unpartitioned space /dev/sda: 7.28 TiB, 8001562173440 bytes, 15628051120 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 4096 bytes

Start         End     Sectors  Size
 2048 15628053167 15628051120  7.3T
```
很好，都刪掉舊的了，按w儲存並離開，並執行 **partprobe** 以重新讀取硬碟
```
sudo partprobe
```
執行fdisk /dev/sda 重新進入fdisk，按p最後一下確認目前table有沒有問題
```
Command (m for help): p
Disk /dev/sda: 7.28 TiB, 8001563222016 bytes, 15628053168 sectors
Disk model: TOSHIBA HDWT380
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 4096 bytes
I/O size (minimum/optimal): 4096 bytes / 4096 bytes
Disklabel type: dos
Disk identifier: 0xf91297ee
```
沒有問題之後按 n來新增分割區，按1或Enter選 1號分割區

First Sector這也直接按 Enter

接著輸入你想要多少容量的大小，就輸入 +size{K,M,G,T,P}，例如我要20G，就輸入+20GB

看你要建立多少個分割區就重複以上步驟6~8幾次!

最後按w儲存後離開，執行 partprobe 以重新讀取硬碟

以上，分割區的部分大功告成~~

***


## 建立RAID區

看到磁碟狀態 & 重建狀況 & 重建預估時間 等等的資訊

看一下進度跟RAID詳細內容，完成後便會長這樣

```
root@ies:/home/ies# cat /proc/mdstat
Personalities : [linear] [multipath] [raid0] [raid1] [raid6] [raid5] [raid4] [raid10]
md0 : active raid1 sdb[1] sda[0]
      7813894464 blocks super 1.2 [2/2] [UU]
      bitmap: 0/59 pages [0KB], 65536KB chunk

unused devices: <none>
```