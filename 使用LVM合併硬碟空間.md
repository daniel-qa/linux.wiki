
https://vincent-technology.blogspot.com/2018/09/linuxlvm.html

https://linux.vbird.org/linux_basic_train/centos8/unit14.php#14.2

* [LVM 放大實例](https://github.com/daniel-qa/linux/wiki/LVM-%E6%94%BE%E5%A4%A7%E5%AF%A6%E4%BE%8B)

## 彈性化處理 LVM 檔案系統

**LVM 最重要的任務就是進行裝置的容量放大與縮小**，不過，前提是在該裝置下的檔案系統能夠支援放大與縮小才行。 目前在 CentOS 8 上面主要的兩款檔案系統中， ext4 可以放大與縮小，但是 xfs 檔案系統則僅能放大而已。因此使用上需要特別注意。

從上面的案例中，讀者可以知道 myvg 這個 VG 的總容量 1.1G 當中，有 500M 給 /dev/myvg/mylv 而 300M 給 /dev/myvg/mylvm2，

因此剩下大約 300MB 左右，讀者可以使用『**vgdisplay myvg** 』 來查詢剩餘的容量。若需要將檔案系統放大，則需要進行：

```
先將 mylvm2 放大
再將上面的檔案系統放大
```
上述兩個步驟的順序不可錯亂。將 mylvm2 放大的方式為：



## LVM 基礎： PV, PE, VG, LV 的意義

![](https://linux.vbird.org/linux_basic_train/centos8/unit14/centos7_lvm.jpg)

## LVM 實做流程 [#](https://linux.vbird.org/linux_basic_train/centos8/unit14.php#14.2)

管理員若想要處理 LVM 的功能，應該從 partition --> PV --> VG --> LV --> filesystem 的角度來處理

* PV 階段
```
# 搜尋(scan)
pvscan
```
* VG 階段

VG 比較需要注意的有三個項目：
```
VG 內的 PE 數值需要是 2 的倍數，如果沒有設定，預設會是 4MB
VG 需要給名字
需要指定哪幾個 PV 加入這個 VG 中。
根據上述的資料，使用 vgcreate --help 可以找到相對應的選項與參數，於是使用如下的指令來完成 VG 的任務：
```
```
# 搜尋
vgscan
```
* LV 階段

LV 為實際被使用在檔案系統內的裝置，建置時需要考量的項目大概有：
```
使用哪一個 VG 來進行 LV 的建置
使用多大的容量或多少個 PE 來建置
亦需要有 LV 的名字
```
* 依實體層級範圍依序查詢

```
pvdisplay | vgdisplay | lvdisplay | df, mount
```

***

## 使用LVM合併硬碟空間

* 安裝LVM套件
```
apt install lvm2 dmsetup mdadm reiserfsprogs xfsprogs
```

* 查看磁碟

由下列可知，共有兩顆硬碟，分別為sda、sdb。
其中sda已經被分割過了，分成sda1。
```
$lsblk
NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT
sda           8:0    0 931.5G  0 disk
└─sda1        8:1    0 931.5G  0 part
sdb           8:16   0 931.5G  0 disk
```

## 管理硬碟

接下來要刪除sda1分割區，並重新分割成LVM分割區。
```
$fdisk /dev/sda
```
Command (m for help): m  #指令查詢

* 列出磁碟資訊
```
# fdisk -l
```
* 進入磁碟分割功能
* 列出所有分割形態
```
   l   list known partition types
```
```
Aliases:
   linux          - 83
   swap           - 82
   extended       - 05
   uefi           - EF
   raid           - FD
   lvm            - 8E
```
* 新建一個磁區
```
Command (m for help): n     <--新建一個磁區 (磁區大小：20480M)
```
![](https://github.com/daniel-qa/linux/blob/master/PIC/lvm-fdisk.png?raw=true)



```
Command (m for help): p  #顯示磁碟分割區
Disk /dev/sda: 931.5 GiB, 1000204886016 bytes, 1953525168 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: gpt
Disk identifier: C25BB6AD-BEB0-43F5-BDA2-34B067A5BEE5

Device     Start        End    Sectors   Size Type
/dev/sda1   2048 1953523711 1953521664 931.5G Microsoft basic data

Command (m for help): d  #刪除sda1分割區
Selected partition 1
Partition 1 has been deleted.

Command (m for help): n  #新增sda1分割區
Partition number (1-128, default 1):  #Enter
First sector (34-1953525134, default 2048): #Enter
Last sector, +sectors or +size{K,M,G,T,P} (2048-1953525134, default 1953525134): [分割區大小]
#如:
#900G
#輸入Enter直接將最大磁碟空間作為分割區
Created a new partition 1 of type 'Linux filesystem' and of size 931.5 GiB.
Partition #1 contains a ntfs signature.

Do you want to remove the signature? [Y]es/[N]o: Y

Command (m for help): t  #顯示分割區資訊

Hex code (type L to list all codes): 31  #Linux LVM
Changed type of partition 'Linux filesystem' to 'Linux LVM'.

Command (m for help): w  #寫入磁碟
The partition table has been altered.
Calling ioctl() to re-read partition table.
Syncing disks.

```

## 建立LVM 物理卷

PV：物理卷，是LVM系統的最底層的，可以是整顆硬碟，也可以是分割區。

```
$pvcreate /dev/sda1 /dev/sdb1
```
  Physical volume "/dev/sda1" successfully created.
  Physical volume "/dev/sdb1" successfully created.*附註:

刪除LVM分割區為
```
pvremove /dev/sda1 /dev/sdb1
```

