## 產生 SSH Key

> windwos 也是相同的產 ssh key方式


https://dotblogs.com.tw/Echo/2017/06/28/Linux_AuthorizedKeys_Setting

### 首先輸入指令來產生 key
```
ssh-keygen
```
接著會詢問產生的ssh key要存放的位置

這時選擇要放的位置 預設為 /home/username/.ssh/id_rsa

如果不同伺服器會使用不同的key 則改變key的位置 (例如： /home/username/.ssh/id_rsa_ubuntu)
```
Generating public/private rsa key pair.
Enter file in which to save the key (/home/username/.ssh/id_rsa):
```
接著會詢問要不要設定 passphrase，空白表示不設定

如果有設定passphrase，則每次用此key登入都需要輸入這個密碼 (安全性較高，可依個人需求設定)
```
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
```
接下來就會產生key到指定位置了

會有兩個key 一個有副檔名 .pub 為公鑰，而沒有副檔名的為私鑰

注意私鑰要保存好 絕對不能被竊取

### 公鑰設定放到伺服器上

* 方法一、透過 ssh-copy-id
```
ssh-copy-id -i your_key_path username@server_host
```
* 方法二、直接將公鑰資料複製到 server 的 ~/.ssh/authorized_keys 中

使用指令將本機公鑰附加至本機 Authorized_keys。
```
cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
```


## 錯誤處理


* 查看 auth.log
```
/var/log/auth.log
```
SyslogFacility AUTHPRIV 选项用于将 OpenSSH 的认证相关日志消息记录到 AUTHPRIV syslog 设施中。

在大多数 Linux 系统上，默认情况下，AUTHPRIV 设施的日志文件为 /var/log/secure 或 /var/log/auth.log，


### 仍要輸入帳密


确保以下设置处于打开状态：

* /etc/ssh/sshd_config
```
PubkeyAuthentication yes
PasswordAuthentication yes
ChallengeResponseAuthentication no
```

PasswordAuthentication no  會無法使用密碼登入

如果您修改了sshd_config文件，请重启SSH服务以使更改生效：
```
sudo service ssh restart
```


* Authentication refused: bad ownership or modes for directory /home/ies

```
这个问题通常是由于目录 /home/ies 的权限设置不正确所导致的。

SSH 对于用户的家目录（/home/username）有严格的要求，以确保用户的私钥和授权文件得到适当的保护。

要解决此问题，您可以采取以下步骤：

检查家目录权限： 确保 /home/ies 目录的所有权属于 ies 用户，并且权限设置正确。
家目录的权限应为 755（即 rwxr-xr-x），而不是开放给其他用户写入权限。
运行以下命令来设置权限：

sudo chown ies:ies /home/ies
sudo chmod 755 /home/ies
```

### 當在使用SSH連線到別台主機時，有時會出現以下錯誤。若是有此錯誤的話。可參考以下解決方式。
錯誤訊息
```
[root@localhost ~]# ssh 192.168.2.151
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
IT IS POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY!
Someone could be eavesdropping on you right now (man-in-the-middle attack)!
It is also possible that the RSA host key has just been changed.
The fingerprint for the RSA key sent by the remote host is
7e:68:8c:e5:09:9f:0d:5f:a4:47:07:a5:69:24:9a:bf.
Please contact your system administrator.
Add correct host key in /root/.ssh/known_hosts to get rid of this message.
Offending key in /root/.ssh/known_hosts:33
RSA host key for 192.168.2.151 has changed and you have requested strict checking.
Host key verification failed.
```
有幾種處理方式(選適合的)
```
[root@localhost ~]# ssh-keygen -R 192.168.2.151
```
#將此有問題的移除，下次登入就可正常。


***

看起来你可能在 MTPuTTY 中使用了一个不兼容的密钥格式。MTPuTTY 通常需要 PuTTY 格式的密钥（.ppk 格式），而不是 OpenSSH 格式的密钥（.id_rsa 格式）。

要在 MTPuTTY 中使用 SSH 密钥，你需要将 OpenSSH 格式的密钥转换为 PuTTY 格式（.ppk）。

这可以通过 PuTTYgen 工具来完成，PuTTYgen 可以导入 OpenSSH 格式的密钥并将其转换为 PuTTY 格式。

以下是一般步骤：

打开 PuTTYgen：

打开 PuTTYgen 工具。 导入现有的 OpenSSH 密钥：

在 PuTTYgen 中，选择 "Load" 按钮。 浏览并选择你的 OpenSSH 格式的私钥文件（.id_rsa）。 转换密钥格式：

PuTTYgen 将询问是否要保存该密钥的副本以及选择的格式。选择 "Save private key" 选项。 选择保存的位置和文件名，并确保文件格式是 PuTTY 私钥文件（.ppk）。 在 MTPuTTY 中使用转换后的密钥：

打开 MTPuTTY，并在会话设置中选择已经转换为 PuTTY 格式的密钥文件（.ppk）。 保存这个新的会话配置，并尝试连接，MTPuTTY 应该能够使用 PuTTY 格式的密钥来进行 SSH 登录。

***

### MTPuTTY 設定 ssh key

1 . 要先新增一個 session

2 . 在 **Connection** 中設定 **SSH->AUTH->Private key file for authentication**”（用於驗證的私鑰文件）。

   選擇你的私鑰
    
![](https://github.com/daniel-qa/linux/blob/master/PIC/PuTTY%20seeeion.png?raw=true)

![](https://github.com/daniel-qa/linux/blob/master/PIC/PuTTY%20seeeion2.png?raw=true)

![](https://github.com/daniel-qa/linux/blob/master/PIC/PuTTY%20seeeion3.png?raw=true)