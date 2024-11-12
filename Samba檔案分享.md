* 新增現有使用者

```
smbpasswd -a rd
```


* nobody:nogroup 

使用 chown -R nobody:nogroup web 命令可以将目录及其所有子文件和子目录的所有者和组更改为 nobody 和 nogroup。这个操作通常用于配置文件和目录的权限，以允许对它们的公共访问
```
chown -R nobody:nogroup  /web
```

***

* 用指令除錯

1 . 在命令提示符下执行以下命令，以中断到 \192.168.0.236 的所有连接：

```
net use \\192.168.0.236 /delete
```

2 .然后再次尝试连接到共享文件夹：
```
net use z: \\192.168.0.236\tmp /user:rd
```

这应该可以解决您遇到的问题。如果问题仍然存在，可能还需要检查其他配置或网络设置。

***

接著我們會再進一步把資料夾掛載成本機磁碟的樣子。首先「本機」(也就是我的電腦)按右鍵，選擇「連線網路磁碟機」，選擇你要掛載的磁碟機代號，資料夾則打 Linux 主機 IP + 資料夾名稱。

![](https://github.com/daniel-qa/linux/blob/master/PIC/%E9%80%A3%E7%B7%9A%E7%B6%B2%E8%B7%AF%E7%A3%81%E7%A2%9F.png?raw=true)

***

### 安裝 & 新增使用者 

* 安裝
```
#apt-get install samba
```
* 新增Smbuser 使用者
```
# adduser smbuser --shell /bin/false
```

帳號用途為分享磁碟，所以應該不需有登入 Shell 和操作 Shell 需求。

* 將Smbuser 帳號新增到Samba
```
# smbpasswd -a smbuser

or

smbpasswd -a rd          # 現有使用者
```

### Samba檔案分享
(事實上就是 CIFS )

* smba 掛載
```
sudo mount -t cifs //<vpsa_ip_address>/<export_share> /mnt/<local_share>

mount -t cifs -o username=alex,passowrd=xxxx 裝置網址 /mnt 
smbmount -o username="smbuser",password="smbuser" //192.168.0.233/share /mnt/smb
```

* 範例 

/etc/samba/smb.conf
```
[sokrates]                       
comment = Just share Sokrates directory #一些簡易說明
path = /sokrates_cn           #實際放行的目錄
public = no                        #要不要開放訪客進入 (當然不要)
browseable = yes             #要不要能夠被瀏覽到名稱(不是查看內容)
writable = yes                   #能否寫入 (smb 控制的)
create mode = 0777           #建立檔案的預設權限
directory mode = 0777        #建立目錄的預設權限
write list = smbuser             #哪個帳號或群組的用戶可以寫入
valid users = smbuser        #不是寫入權限，而是能用此資源的人(是否唯讀要看設定)
```

去掉註解
```
[sokrates]                       
comment = Just share Sokrates directory 
path = /sokrates_cn          
public = no                  
browseable = yes             
writable = yes               
create mode = 0777           
directory mode = 0777        
write list = smbuser
valid users = smbuser
```
* 允許公開存取
```
[sokrates]                       
comment = Just share Sokrates directory 
path = /sokrates_cn          
public = yes
browseable = yes             
writable = yes               
create mode = 0777           
directory mode = 0777      
```

**没有 write list 或 valid users：这意味着没有额外的限制，任何人都可以访问此共享并进行读写操作。权限由操作系统的文件系统权限决定**。

* 重啟Samba
```
service smbd restart
```

* 檢查

```
 # netstat -tnl
 Active Internet connections (only servers)
 Proto Recv-Q Send-Q Local Address               Foreign Address             State
 tcp        0      0 0.0.0.0:139                 0.0.0.0:*                   LISTEN
 tcp        0      0 0.0.0.0:445                 0.0.0.0:*                   LISTEN
```
通常，SMB 会使用这两个端口来进行通信：

* 端口 139：SMB over NetBIOS

* 端口 445：SMB over TCP/IP（现代 Windows 系统使用这个端口）

如果这两个端口在监听状态，并且你的机器是 Windows 或运行类似 Samba 的 Linux 服务器，那么 SMB 服务已经启用。

### Windows上访问Linux上的Samba共享

* 掛載
```
「本機」(也就是我的電腦)按右鍵，選擇「連線網路磁碟機」，選擇你要掛載的磁碟機代號，資料夾則打 Linux 主機 IP + 資料夾名稱。
```

* 存取
```

在Windows上，打开资源管理器（文件资源管理器）。

在资源管理器的地址栏中输入Linux机器的IP地址或主机名，并按回车键。

如果一切设置正确，您应该能够看到列出的共享文件夹。单击要访问的共享文件夹。


以IP 位址是 192.168.1.88 為例，就可以用 smb://192.168.1.228/public 

```

***
* 將 linux 帳號新增至 Samba 使用者



在smb.conf文件中，定義Samba使用者。在[global]區塊下方添加以下內容：

/etc/samba/smb.conf
```
[global]
   ...
   security = user
   ...
```   

security = user 選項指示Samba使用者驗證使用者名稱和密碼。

1. 在smb.conf文件的底部，添加一個新的區塊，定義您要將Linux帳號映射到Samba使用者的共享。例如：

```
[myshare]
   comment = My Shared Folder
   path = /path/to/shared/folder
   browseable = yes
   read only = no
   valid users = myuser
```

myshare是共享的名稱。

comment是對共享的描述。

path是共享資源的路徑。

browseable 指示共享是否在瀏覽器中可見。

read only 指示是否僅為只讀權限。

valid users 指定可以訪問這個共享的Samba使用者。


儲存並退出編輯器。

現在，重新啟動Samba服務，以應用您的配置更改：

```
sudo service smbd restart
```

為Samba中的使用者設置密碼，使用以下命令：
```
sudo smbpasswd -a myuser
```

輸入兩次密碼以確認。

這樣，您已經將Linux帳號新增至Samba使用者，並且可以使用Samba共享來訪問指定的資源。請記住，為了提高安全性，請確保僅授予需要訪問權限的使用者訪問權限，並確保您的Samba配置是安全的。



***
### 問題排除

> Windows 10 無法登入 SAMBA
```
windows 10要看到samba

HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\LanmanWorkstation\Parameters
在 Parameters 上按右鍵 → 新增 → DWORD (32-bit) 值(D) → AllowInsecureGuestAuth 

→ 點兩下 AllowInsecureGuestAuth 數值資料填入 1 → 確定

重啟即完成。
```

### samba 帳戶問題

* 如果出現 Failed to add entry for user test. 表示 Linux 系統並沒有該帳戶，建議你檢視一下 Linux 帳戶 是否建立錯誤。
改變 Samba 帳戶密碼

採用刪除 Samba 帳號再新增:
```
smbpasswd -x $SambaUser
smbpasswd -a $SambaUser
```
配置好 smb.conf 後，增加(刪除) Samba 帳號，怎麼 Windows 不能(還能)登入？
重啟服務即可，Samba 有時不會即時更新組態:
```
sudo service smbd restart
```
列出 Samba 帳戶:
```
sudo pdbedit -L -v
```
