# RAID

## RAID 0

https://hackmd.io/@cwhu/SkpHEAy9u

https://blog.51cto.com/u_15266039/4967648

### [事前準備](https://github.com/daniel-qa/linux/wiki/RAID-0-%E4%BA%8B%E5%89%8D%E6%BA%96%E5%82%99)

### 建立RAID 0 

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

* 查看RAID 0
```
cat /proc/mdstat    
```
* 查看RAID0详细信息
```
mdadm -D /dev/md0
```

### 格式化分区
```
mkfs.xfs /dev/md0 
```
```
blkid /dev/md0 
```

### 格式化后挂载
* 创建挂载目录
```
mkdir /raid0
```
* 将/dev/md0挂载到/raid0
```
mount /dev/md0 /raid0/
```

***
## 問題排除
```
mdadm: cannot open /dev/sdb: No such file or directory
```

這是什麼原因呢？因爲在虛擬機中添加完硬盤後，需要重啓才能識別這些硬盤設備。

所有解決方法很簡單，重啓下服務器就行了。