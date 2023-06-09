### Software RAID 1

1.磁盘分区：

> 在安装过程中，当提示进行分区时选择"手动"分区。在要用于RAID 1的驱动器上创建两个大小相等的分区。确保将分区类型设置为"Linux RAID"（类型代码fd）。

2. 安裝 mdadm
```
sudo apt-get install mdadm
```
