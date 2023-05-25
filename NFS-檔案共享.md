https://blog.xuite.net/camelchen/Linux/233311157

在 Ubuntu 上使用 NFS（Network File System）進行檔案共用，您需要完成以下步驟：

* 安裝 NFS 套件：

首先，確保您的系統上已安裝 nfs-kernel-server 套件，它是用於提供 NFS 伺服器功能的套件。
```
sudo apt update
sudo apt install nfs-kernel-server
```

* 配置共享目錄：確定您要共享的目錄已存在並具有適當的權限。編輯 /etc/exports 檔案，添加共享設定。

> sudo nano /etc/exports

在檔案的末尾，添加共享目錄的設定。例如：

```
/path/to/shared/directory   client_ip(rw,sync,no_subtree_check)
```
將 /path/to/shared/directory 替換為您要共享的目錄的實際路徑，並將 client_ip 替換為允許存取該共享目錄的客戶端 IP 位址。rw 表示以讀寫模式共享，sync 表示同步寫入，no_subtree_check 表示不檢查子目錄。

您可以添加多個共享目錄的設定，每個設定佔一行。
```
```