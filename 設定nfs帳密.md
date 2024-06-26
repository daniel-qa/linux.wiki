# 設定nfs帳密


如果你想要在 NFS 共享中设置访问帐户和密码认证，可以采取以下步骤：

* 创建用户和组：

首先，在 NFS 服务器上创建一个用户，并确保该用户具有适当的文件和目录访问权限。例如，可以使用以下命令创建用户和组：

```
sudo adduser nfsuser  # 创建一个名为 nfsuser 的用户
sudo mkdir -p /web/sokradeo  # 创建 NFS 共享的目录
sudo chown -R nfsuser:nfsuser /web/sokradeo  # 将目录所有权分配给 nfsuser 用户
```
* 配置 NFS 导出：

编辑 /etc/exports），添加带有 sec=... 选项的条目以配置安全性选项。例如：

```
/web/sokradeo    *(rw,sec=sys,subtree_check,secure,no_root_squash)
```
这里的 **sec=sys** 表示**使用系统级别的安全性（基于系统用户和组）**，而 **secure** 选项会**要求客户端在连接时提供身份验证凭据**。

*重新加载 NFS 服务：

在完成配置后，重新加载 NFS 服务以使更改生效：

```
sudo exportfs -ra
```
* 设置客户端访问：

在客户端上，确保安装了 NFS 客户端软件包，并使用 mount 命令挂载 NFS 共享：

```
sudo mount -t nfs -o username=nfsuser,password=password server:/web/sokradeo /mnt/nfs
```
其中 username 是 NFS 服务器上的用户名，password 是对应的密码，server 是 NFS 服务器的地址或主机名，/mnt/nfs 是客户端上的挂载点。

这些步骤将帮助你设置帐户和密码认证的 NFS 共享，确保访问的安全性和权限控制。