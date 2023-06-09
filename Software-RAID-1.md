### Software RAID 1

* [Software RAID 1 _事前準備](https://github.com/daniel-qa/linux/wiki/Software-RAID-1-_%E4%BA%8B%E5%89%8D%E6%BA%96%E5%82%99)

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

>--create /dev/md0：创建一个名为 /dev/md0 的 RAID 阵列。你可以根据需要选择其他名称。

>--level=1：指定 RAID 的级别为 1，即镜像级别。RAID 1 使用两个磁盘驱动器，并将数据完全复制到每个驱动器中。

>--raid-devices=2：指定 RAID 中的驱动器数量为 2。在此示例中，使用两个驱动器。

>/dev/sdX1 /dev/sdY1：指定用于 RAID 阵列的驱动器。将 /dev/sdX1 和 /dev/sdY1 替换为实际的驱动器设备名称。

* EX
```
sudo mdadm --create /dev/md0 --level=1 --raid-devices=2 /dev/sda1 /dev/sdb1
sudo mdadm --create /dev/md0 --level=1 --raid-devices=2 /dev/sda /dev/sdb
```

这两个命令的主要差异在于指定磁盘设备的方式。

/dev/sda 和 /dev/sdb。这意味着在创建 RAID 1 阵列时，整个磁盘将被用于阵列，并且不需要事先创建分区。
这种方式适用于那些不需要对磁盘进行分区的特定情况。

总的来说，使用分区设备创建 RAID 阵列可以提供更好的灵活性和管理选项。
然而

如果你只需简单地将整个磁盘用于 RAID 阵列，而不需要分区管理，直接使用磁盘设备可能更为方便。

选择哪种方式取决于你的需求和具体情况。

4. 监视阵列：

> 可以使用以下命令监视阵列的状态：
```
cat /proc/mdstat
```
它应该显示阵列的创建过程以及同步的进度。

5.创建文件系统：
> 一旦阵列同步完成（这可能需要一些时间，具体取决于驱动器的大小），你可以在RAID阵列上**创建文件系统**。

例如，要创建 **ext4文件系统**，使用以下命令：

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


