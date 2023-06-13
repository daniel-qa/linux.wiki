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