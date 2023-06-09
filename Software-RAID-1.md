### Software RAID 1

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

d：刪除分割區
F：列出沒被分割的區域
n：新增一個新分割區
p：列出現在的分割表
w：儲存並離開
q：離開但並不儲存
可以看到有q這個選項，所以如果手殘的話還有得挽救哈


***
1.磁盘分区：

> 在安装过程中，当提示进行分区时选择"手动"分区。在要用于RAID 1的驱动器上创建两个大小相等的分区。确保将分区类型设置为"Linux RAID"（类型代码fd）。

2. 安裝 mdadm
```
sudo apt-get install mdadm
```
3. 创建RAID阵列：

> 使用mdadm命令创建RAID 1阵列。将/dev/sdX1和/dev/sdY1替换为实际的分区名称（你之前创建的）。
```
sudo mdadm --create /dev/md0 --level=1 --raid-devices=2 /dev/sdX1 /dev/sdY1
```
4. 监视阵列：

> 可以使用以下命令监视阵列的状态：
```
cat /proc/mdstat
```
它应该显示阵列的创建过程以及同步的进度。

5.创建文件系统：
> 一旦阵列同步完成（这可能需要一些时间，具体取决于驱动器的大小），你可以在RAID阵列上创建文件系统。例如，要创建ext4文件系统，使用以下命令：
```
sudo mkfs.ext4 /dev/md0
```

6. 挂载RAID阵列：
> 为RAID阵列创建一个挂载点，并使用以下命令将其挂载：
```
sudo mkdir /mnt/raid
sudo mount /dev/md0 /mnt/raid
```
7.配置阵列在启动时挂载：
> 为确保RAID阵列在系统启动时自动挂载，你需要编辑/etc/fstab文件并添加一个相应的条目。打开终端，运行以下命令以编辑该文件：

* sudo nano /etc/fstab
```
/dev/md0   /mnt/raid   ext4   defaults   0   0
```


