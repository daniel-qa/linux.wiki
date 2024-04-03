* [NFS 檔案共享是否需要輸入帳密](https://github.com/daniel-qa/linux/wiki/NFS-%E6%AA%94%E5%AF%A2%E5%85%B1%E4%BA%AB%E6%98%AF%E5%90%A6%E9%9C%80%E8%A6%81%E8%BC%B8%E5%85%A5%E5%B8%B3%E5%AF%86)

* [NFS伺服器端設定身份驗證機制]()

https://blog.xuite.net/camelchen/Linux/233311157

* 查看目前的 nfs server 分享的資料夾 (要有 root 權限)
```
showmount -e
```

在 Ubuntu 上使用 NFS（Network File System）進行檔案共用，您需要完成以下步驟：

* 1.安裝 NFS 套件：

首先，確保您的系統上已安裝 nfs-kernel-server 套件，它是用於提供 NFS 伺服器功能的套件。
```
sudo apt update
sudo apt install nfs-kernel-server
```

* 2.配置共享目錄：確定您要共享的目錄已存在並具有適當的權限。編輯 /etc/exports 檔案，添加共享設定。

> sudo nano /etc/exports

在檔案的末尾，添加共享目錄的設定。例如：

```
/path/to/shared/directory   client_ip(rw,sync,no_subtree_check,no_root_squash)
```
```
不限定ip
/path/to/shared/directory *(rw,sync,no_root_squash)
```

將 /path/to/shared/directory 替換為您要共享的目錄的實際路徑，並將 client_ip 替換為允許存取該共享目錄的客戶端 IP 位址。rw 表示以讀寫模式共享，sync 表示同步寫入，no_subtree_check 表示不檢查子目錄。

no_root_squash, 代表可以改變資料夾權限

您可以添加多個共享目錄的設定，每個設定佔一行。

```
/tmp         192.168.100.0/24(ro)   localhost(rw)   *.ev.ncku.edu.tw(ro,sync)
[分享目錄]   [第一部主機(權限)]     [可用主機名]    [可用萬用字元]
```

* 3.重新載入 NFS 設定：保存 /etc/exports 檔案後，執行以下命令重新載入 NFS 設定。
```
sudo exportfs -a
```
* 4.啟動 NFS 服務：啟動 NFS 伺服器服務。
```
sudo systemctl start nfs-kernel-server
```

* 您也可以設置 NFS 服務在開機時自動啟動：
```
sudo systemctl enable nfs-kernel-server
```
***
* 設定客戶端：在要存取共享目錄的客戶端上，確保安裝了 nfs-common 套件。
```
sudo apt update
sudo apt install nfs-common
```
* 在客戶端上掛載共享目錄：使用 mount 命令在客戶端上掛載共享目錄。
```
sudo mount server_ip:/path/to/shared/directory /mnt/destination
```
將 server_ip 替換為 NFS 伺服器的 IP 位址，/path/to/shared/directory 替換為共享目錄的路徑，並將 /mnt/destination 替換為本地目錄，用於掛載共享目錄。

確保在客戶端上指定的目的地目錄存在並具有適當的權限。