Software RAID 1 _事前準備 [#](https://hackmd.io/@cwhu/SkpHEAy9u)

## 建立硬碟分區 ( Disk partition)

* 查看目前硬碟的掛載情況
```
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


==> 因超過 8T  故下面使用 gdisk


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

***


## 建立RAID區

* 先安裝 mdadm
```
sudo apt-get install mdadm
```

接著短短2行就建立了RAID陣列
```
mdadm --create --auto=yes /dev/md0 --level=1 \
--raid-device=2 --spare-devices=1 /dev/sda{1,2,3}

```
什麼！你說太快了？好吧，以下來說明一下參數

```
/dev/md0             # 建立的raid名稱
--level=1            # RAID1
--raid-device=2      # 2個分割區
--spare-devices=1    # 1個備援
/dev/sda{1,2,3}      # 分別是sda1, sda2, sda3 這3個分割區
```

就按照你的需求輸入你自己需要的參數吧
稍等一下等他跑完，可以輸入

```
mdadm --detail /dev/md0
cat /proc/mdstat
```

看一下進度跟RAID詳細內容，完成後便會長這樣

```
root@ies:/home/ies# mdadm --detail /dev/md0
/dev/md0:
           Version : 1.2
     Creation Time : Fri Jun  9 07:29:37 2023
        Raid Level : raid1
        Array Size : 7813894464 (7.28 TiB 8.00 TB)
     Used Dev Size : 7813894464 (7.28 TiB 8.00 TB)
      Raid Devices : 2
     Total Devices : 2
       Persistence : Superblock is persistent

     Intent Bitmap : Internal

       Update Time : Mon Jun 12 08:51:57 2023
             State : clean
    Active Devices : 2
   Working Devices : 2
    Failed Devices : 0
     Spare Devices : 0

Consistency Policy : bitmap

              Name : ies:0  (local to host ies)
              UUID : ba923eb5:66f6b1b8:fb90c5bc:d880e409
            Events : 9631

    Number   Major   Minor   RaidDevice State
       0       8        0        0      active sync   /dev/sda
       1       8       16        1      active sync   /dev/sdb
```
以上，就完成了RAID的建置 ~


### 格式化與掛載

建置完RAID之後，還需格式化並掛載才能使用

因為我這邊是預計透過SAMBA，使win10可以存取這個磁碟陣列

詳細步驟可以看 [這邊](https://hackmd.io/@cwhu/S1OgwzAt_)

因此我會格式化成 NTFS 格式，依序輸入以下指令

```
mkfs -t ntfs /dev/md0
# 這裡要稍等一下...
mkdir /mnt/raid
mount /dev/md0 /mnt/raid
```

如果不要 NTFS，也可改用 EXT4

```
sudo mkfs.ext4 /dev/md0
```

挂载文件系统：创建一个目录作为挂载点，并将ext4文件系统挂载到该目录：
```
sudo mkdir /mnt/raid
sudo mount /dev/md0 /mnt/raid
```


* 開機自動掛載
```
sudo nano /etc/fstab
```
在/etc/fstab文件的末尾添加一行，指定要挂载的设备和挂载点：
```
/dev/md0   /mnt/raid   ext4   defaults   0   0
```

0：这是用于指定是否应该对该文件系统进行备份的字段。在此设置为0，表示不备份。

0：这是用于指定在进行磁盘检查时以何种顺序挂载文件系统的字段。在此设置为0，表示不需要进行顺序检查。