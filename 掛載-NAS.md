# 掛載 NAS

* 要先啟動 nfs server , 才能提供掛載功能，提供 Client 掛載

## 安裝 NFS Server 並設定

```
apt-get install nfs-kernel-server
```
* 要設置權限

sudo nano /etc/exports
```
/tmp 192.168.1.0/24(rw,sync,no_subtree_check)

/tmp 192.168.1.217(rw,sync,no_subtree_check)
```

* 重新加载导出配置：

```
sudo exportfs -ra
```

* 启动并启用NFS服务：
```
sudo systemctl stop nfs-server
sudo systemctl start nfs-server
sudo systemctl enable nfs-server
sudo systemctl status nfs-server
```

* nas 分享已完成， client 可以進行掛載


***

* [NFS伺服器端設定身份驗證機制](https://github.com/daniel-qa/linux/wiki/NFS%E4%BC%BA%E6%9C%8D%E5%99%A8%E7%AB%AF%E8%A8%AD%E5%AE%9A%E8%BA%AB%E4%BB%BD%E9%A9%97%E8%AD%89%E6%A9%9F%E5%88%B6)

* [查看 mount 使用說明](https://github.com/daniel-qa/linux/wiki/%E6%9F%A5%E7%9C%8B-mount-%E4%BD%BF%E7%94%A8%E8%AA%AA%E6%98%8E)

* 直接打 **mount** ，會列出系統上詳細的 mount 資訊

### 在Ubuntu 22上使用NFS挂载Web NAS的步骤：

创建一个目录，用于挂载NFS共享。在终端中运行以下命令创建一个目录（例如/mnt/nas）：
使用以下命令将NFS共享挂载到目录中：

```
sudo mount <NFS IP or hostname>:<shared path> /mnt/nas
```
* EX
```
sudo mount 192.168.0.100:/share /mnt/nas
```
其中<NFS IP or hostname>是你的Web NAS的IP地址或主机名，<shared path>是NFS共享的路径。


### 开机时自动挂载NFS共享

编辑 **/etc/fstab** 

在/etc/fstab文件的末尾添加一行，指定要自动挂载的NFS共享。使用以下格式：

```
<NFS IP or hostname>:<shared path> /mnt/nas nfs defaults 0 0
```
* EX
```
192.168.0.100:/share /mnt/nas nfs defaults 0 0
```
* EX
```
92.168.1.2:/volume1/IES/ies3 /mnt /mnt/nas nfs defaults 0 0
```

保存并关闭/etc/fstab文件。

重启你的计算机。在下次启动时，Ubuntu将自动挂载NFS共享到指定的目录（例如/mnt/nas）。


***
### /etc/fstab 的參數說明


* /etc/fstab 格式
```
<文件系统> <挂载点> <文件系统类型> <挂载选项> <备份频率> <文件系统检查顺序>
```
* EX
```
192.168.0.100:/share /mnt/nas nfs defaults 0 0
```

```
备份频率：指定文件系统备份的频率。通常设置为0或不填，表示不备份。

文件系统检查顺序：指定在系统启动时应检查的文件系统的顺序。通常设置为0或不填，表示不检查。
```


***
### mount 常用參數

在使用mount命令挂载文件系统时，你可以使用各种参数来指定挂载选项和配置。以下是一些常用的mount参数的解释：
```
-t <文件系统类型>：指定要挂载的文件系统类型。例如，-t ext4表示要挂载的是ext4文件系统。

-o <挂载选项>：指定要应用的挂载选项。可以同时指定多个选项，用逗号分隔。
   例如，-o rw,uid=1000,gid=1000表示以读写模式挂载，并将用户ID和组ID设置为1000。

--bind：创建一个文件或目录的镜像副本，将其挂载到另一个位置。这对于在不同位置共享文件或目录非常有用。

-o remount：重新挂载一个已经挂载的文件系统，而无需改变挂载点或设备。这允许你更改挂载选项而无需重新挂载整个文件系统。

-o ro：将文件系统以只读模式挂载，禁止对其进行写入操作。

-o rw：将文件系统以读写模式挂载，允许对其进行读取和写入操作。

-o noexec：禁止在文件系统上执行可执行文件。这对于提高安全性很有用，可以防止运行恶意代码。

-o uid=<用户ID>：指定挂载点的所有者用户ID。

-o gid=<组ID>：指定挂载点的所有者组ID。

-o defaults：使用默认的挂载选项。这通常包括适合特定文件系统类型的常规设置。
```
这些只是常见的mount参数之一。你可以通过查阅相关文档或man mount命令来了解更多可用的选项和参数。