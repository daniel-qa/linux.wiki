* NFS伺服器端設定身份驗證機制

在 NFS 伺服器端，您可以使用以下方法之一設定身份驗證機制：

使用 **/etc/exports 文件**：在伺服器端的 /etc/exports 文件中，您可以指定共享資源（共享目錄）以及對應的存取控制設定。**使用 "sec" 參數可以指定要使用的身份驗證機制**。

常見的選項包括：

* sec=sys：使用本機（伺服器端）的使用者和群組資訊進行身份驗證。

* sec=krb5：使用 Kerberos 5 進行身份驗證。

* sec=ntlm：使用 NTLM（Windows 驗證）進行身份驗證。

例如，以下是一個 /etc/exports 文件的範例，指定了使用本機身份驗證（sec=sys）：

```
/shared_directory client1(rw,sec=sys) client2(ro,sec=sys)
```

* 設定範例

> Server 端 : nano /etc/exports

```
/shared_directory client1(rw,sec=sys) client2(ro,sec=sys)
```
> Client 端 : mount

```
mount -t nfs 192.168.0.19:/sharefolder  /nasmnt/shared
```