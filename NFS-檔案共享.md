https://blog.xuite.net/camelchen/Linux/233311157

在 Ubuntu 上使用 NFS（Network File System）進行檔案共用，您需要完成以下步驟：

* 安裝 NFS 套件：

首先，確保您的系統上已安裝 nfs-kernel-server 套件，它是用於提供 NFS 伺服器功能的套件。
```
sudo apt update
sudo apt install nfs-kernel-server
```