查看 mount 使用說明

* mount -v ，可以先查看掛載過程發生的詳細資訊

* 請參考 mount.cifs(8) 手冊頁（例如 man mount.cifs）

```
mount --help
```

```
man mount
```
```
man mount.cifs
```

man mount.cifs 用於查看關於 mount.cifs 命令的手冊頁面。mount.cifs 命令是用於掛載 Windows 共享資料夾的工具，可以在 Linux 系統上掛載使用 CIFS（Common Internet File System）協議的遠端 Windows 共享資料夾。手冊頁面中提供了 mount.cifs 命令的詳細說明、選項和範例。

總結起來，man mount 提供了關於 mount 命令的整體說明，而 man mount.cifs 則提供了針對使用 CIFS 協議掛載 Windows 共享資料夾的 mount.cifs 命令的特定說明。


*** 相關參數說明

```
 -o, --options <list>    comma-separated list of mount options
```