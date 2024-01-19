### ssh key 連線，並設定唯讀權限

> nano ~/.ssh/authorized_keys

```
# 禁止 ssh 登入 , no-pty

no-pty ssh-rsa AAAAB3NzaC1yc...
```


```
# 如果僅需要唯讀操作，那麼 command="rsync --read-only" 就足夠。

command="rsync --read-only" ssh-rsa AAAAB3NzaC1yc...
```

```
no-pty,command="rsync --read-only" ssh-rsa AAAAB3NzaC1yc...

# 在公鑰的開頭增加限制的選項。將 command 設置為 rsync，並在前面加上 no-pty，這樣使用者將無法開啟交互式 shell。
```

```
# 也可以加入 path 限制

no-pty,command="rsync -avh  /path/on/server/" ssh-rsa AAAAB3NzaC1yc...
```


* 設定說明

```
# --server --daemon 

在一個典型的 rsync 伺服器設置中，rsync --server --daemon 不需要在 command 中顯式指定。

當 rsync 伺服器啟動時，它就是以 --server --daemon 的形式運行的。

所以，當你透過 SSH 使用 rsync 伺服器時，不需要在 command 中加入 --server --daemon。

這兩個選項通常是在伺服器的 rsyncd.conf 文件中配置的，以指定伺服器的基本設置，共享的模塊，以及其他相關設置。

所以額外的 --server --daemon 設定不是必需的。
```

```
# -avh

-avh 是 rsync 命令中的一組選項

-a（--archive）：

 這個選項表示以備份模式執行 rsync，保持文件的屬性（包括所有權、權限、時間戳等）並遞歸地同步子目錄。

 簡而言之，-a 等同於 -rlptgoD。

-v（--verbose）：

 啟用詳細模式，rsync 將輸出更多信息，包括複製的文件和目錄。

-h（--human-readable）：

  以人類可讀的方式顯示文件大小。當使用 -h 選項時，文件大小將以 K、M、G 等單位來顯示，使輸出更易讀。
```


* 傳輸頻寬限制 bwlimit 
[#](https://download.samba.org/pub/rsync/rsync.1)

預設為 KB/s  

**Kilobytes Per Second** 的縮寫是 KB/s。

它表示每秒傳輸的千位元組數量。

其中，「千」（Kilo）指的是1000，即1千位元組等於1000位元組。

KB/s 通常用於衡量數據傳輸速率，例如網路下載速度或檔案傳輸速率。


1 KB/s 等於每秒傳輸 1000 個位元組（Bytes）。這是因為在計算儲存容量和數據傳輸速率時，常使用以1000為基數的十進制。

然而，在一些特定的計算情境中，也可能使用以1024為基數的二進制，例如在計算儲存容量時使用「KiB」（Kibibyte）和「MiB」（Mebibyte）等單位。


rsync 將 I/O 限制為 1000 KBytes, 語法是這樣:

```
$ rsync --bwlimit=1000 -avP --delete /home/phpini /backup/
```

bwlimit 以 k(Kbyte/s) 為單位, 所以 3000 = 3M.


1000 KB/s 約等於 8.192 Mbps。

6000 KB/s 約等於 49.152 Mbps。(約 50 Mbps)

3000 KB/s 約等於 24.576 Mbps。(約 25 Mbps)

***

* rsync 備分

要用 root ，比較不會有 Permisson Denied

安裝 rsync
```
apt-get install rsync
```

EX: 228 主機
```
rsync -ah  /opt/backup_test   test@192.168.1.228:/opt/bks/
```

EX: NAS主機
```
rsync -av  /opt/backup_test   daniel@192.168.1.2::NetBackup/IES/
```

* py程式
```
import time
import os
import MySQLdb
import subprocess
import pexpect

pas = '123456'

# rsync -av  /opt/backup_test   daniel@192.168.1.2::IES/
#os.system('rsync -av  /opt/backup_test   daniel@192.168.1.2::IES/')

cmd = 'rsync -ah  /opt/backup_test   daniel@192.168.1.2::IES/'

foo=pexpect.spawn(cmd )
foo.expect('assword:')
foo.sendline('%s' % pas)
foo.interact()
```


* 定期排程

用 jenkins + pexpect.spawn


rsync 基本用法

rsync 參數 來源檔案 目的檔案
```
以下是最常見的幾個參數：
-v：verbose 模式，輸出比較詳細的訊息。
-r：遞迴（recursive）備份所有子目錄下的目錄與檔案。
-a：封裝備份模式，相當於 -rlptgoD，遞迴備份所有子目錄下的目錄與檔案，保留連結檔、檔案的擁有者、群組、權限以及時間戳記。
-z：啟用壓縮。
-h：將數字以比較容易閱讀的格式輸出。
-P, 等同於 --partial --progress 顯示備份過程，只是為了把參數簡單化
rsync 最簡單的用法就是複製本地端的檔案：
rsync -avh myfile.gz /home/pi/tmp/
```
與 cp -r 類似，可將 myfile.gz 複製到 /home/pi/tmp/ 目錄中，不過如果執行第二次時，rsync 就會自動跳過沒有變動的檔案：

* rsync 遠端備份

用法就跟 scp 指令很像，不過 rsync 會更有效率
```
rsync -avzh /mypath/myfile.gz pi@192.168.1.12:/mybackup/
```
* rsync 從遠端抓資料
```
rsync -avzh  pi@192.168.1.12:/mybackup/  /mypath/myfile.gz 
```

* 顯示傳輸進度
```
如果要讓 rsync 在傳輸檔案時可以即時顯示進度，可以加上 --progress 參數：
rsync -avzh --progress pi@192.168.1.12:/mypath/myfile.gz /mybackup/
```

* 拷貝 link
```
-L, --copy-links transform symlink into referent file/dir 
( 會拷貝link 檔)
-K,--keep-dirlinks treat symlinked dir on receiver as dir
```
* link 的問題
```
由於不能直接拷貝 link ，需拷貝下面的資料，再指定至特定目錄
```
ex:
```
#!/bin/sh
rsync -av --password-file=rsyncd.secrets /home/deploy/www/ies/app/current/   daniel@192.168.1.2::IES/RD/current/
rsync -av --password-file=rsyncd.secrets /home/deploy/www/ies/app/shared   daniel@192.168.1.2::IES/RD/
```

由於 current 是 link，故不能直接拷貝，和下一行的指令就有不同

但還是存在同一層目錄( ..RD/ 下面)



* 設定 rsync

/etc/init.d/rsync

RSYNC_ENABLE= false 改成 true


這樣開機的時候就會自動啟動rsync server

接著是設定 rsyncd.conf 以及 rsyncd.secrets
這兩個檔案本身是不存在的，所以必須另外編輯

#vi /etc/rsyncd.conf


* 實戰
```
rsync -av -e ssh  /home/deploy/www/ies/app/releases/20190730024227  iespro@192.168.0.233:/opt/ies_tw/current

rsync -av -e ssh  /home/deploy/www/ies/app/shared  iespro@192.168.0.233:/opt/ies_tw/


#直接傳
rsync -avzh /home/adas/www/ies_en/ habook@104.215.58.41:/opt/ies_en/

而這裡我們多加入一個 -z 參數，目的是讓 rsync 可以自動將資料壓縮後再傳送，並在遠端接收到資料後自動解壓縮，減少網路傳輸的資料量。
```

* 錯誤解決
```
rsync error: syntax or usage error (code 1) at main.c(1422) [client=3.0.6]
```
正确做法：
```
# echo "123456">> /etc/rsync.password
# chmod 600 /etc/rsync.password
# ll /etc/rsync.password
-rw------- 1 root root 7 Mar  9 13:49 /etc/rsync.password
rsync  -az -P /server/files/secure-20161219  rsync_backup@172.16.1.41::backup --password-file=/etc/rsync.password
sending incremental file list
secure-20161219
	51053780 100%   14.31MB/s	0:00:03 (xfer#1, to-check=0/1)
rsync: mkstemp ".secure-20161219.lcnuWA" (in backup) failed: Permission denied (13)
sent 2210982 bytes  received 27 bytes  491335.33 bytes/sec
total size is 51053780  speedup is 23.09
rsync error: some files/attrs were not transferred (see previous errors) (code 23) at main.c(1039) [sender=3.0.6]

/etc/rsyncd.secrets 是用户名和密码。
cat /etc/rsyncd.secrets
tiankonguse:password
```

* 設定免輸入密碼
```
1.產生 ssh key
ssh-keygen
完成之後，你可以在.ssh目錄下看到兩個檔案，id_rsa 就是你的私鑰，而 id_ras.pub 則是你的公鑰。

2.拷貝到要登入的主機
$ ssh-copy-id -i  username@server_host
範例:
ssh-copy-id -i  root@47.56.126.53
```

* 計算時間的 py 

```
import datetime,time
import os

# Start Time
starttime = datetime.datetime.now()

# Porgram
os.system('sh nasrsync.sh')

# Get Total Time
endtime = datetime.datetime.now()
print((endtime - starttime).seconds)

# Time Format
seconds = (endtime - starttime).seconds
m, s = divmod(seconds, 60)
h, m = divmod(m, 60)
print("%02d:%02d:%02d" % (h, m, s))
```


* rsync 指定檔案類型

如果只想要備份某些特定的檔案，可以將 --exclude 與 --include 配合使用，例如只備份所有 *.c 的 C 語言原始碼：
```
rsync -avh --include '*.c' --include '*/' --exclude '*' myfolder/ backup/




 sending incremental file list
./
find_edimax.c
src/
src/pack.c

sent 3.74K bytes  received 69 bytes  7.62K bytes/sec
total size is 3.50K  speedup is 0.92
```

這裡我們加入兩個 --include 來指定要備份的檔案比對規則，*.c 就是包含所有 C 語言的原始碼檔案，而另外一個 */ 的意思是指包含所有的目錄，若沒有加上包含目錄的參數，所有的目錄就會被後面 --exclude 排除，造成所有子目錄中的 *.c 也跟著被排除。最後加上一個 --exclude 排除其餘所有的檔案，請注意 --exclude 要放在 --include 之後，順序不可以對調。

* 範例
```
#只需要 Copy CoverImage.jpg

HiTeach上傳固定的圖檔 
/cms/ezcms_contents/18721/Images/CoverImage.jpg


rsync -avh  --include 'CoverImage.jpg' --include '*/' --exclude '*' rd@47.110.187.117://nasmnt/cms/ /softdata/cms/

```

* 先壓縮，再傳輸

而這裡我們多加入一個 -z 參數，目的是讓 rsync 可以自動將資料壓縮後再傳送，並在遠端接收到資料後自動解壓縮，減少網路傳輸的資料量。
rsync 也可以將遠端的檔案備份至本地端，其語法也跟 scp 類似：
```
rsync -avzh pi@192.168.1.12:/mypath/myfile.gz /mybackup/
```

* rsync 設定 80 Port

修改远程服务器上 SSH 服务器的配置文件，通常是 /etc/ssh/sshd_config。找到并确保以下设置：

```
Port 22
Port 80
```

这将设置 SSH 服务器监听在端口 80 上。

重新启动 SSH 服务以使更改生效
```
sudo service ssh restart
```

p.s 監聽的 port，必須沒有使用，比如不能被 apache 使用 80 port