

# 首先從 ISO 映像啟動到 Ubuntu。  
First boot into Ubuntu from an ISO image.

https://askubuntu.com/questions/142300/how-to-fix-error-unknown-filesystem-grub-rescue
https://ubuntuforums.org/showthread.php?t=1599293

1. 找到 Ubuntu 分區和包含 GRUB 模塊的文件夾。
```
ls- 應該返回所有已知的驅動器 (hdX) 和分區 (hdX,Y)

ls (hdX,Y)/- 應該顯示分區根目錄的內容。
   如果您收到“錯誤：未知文件系統”，這不是您的 Ubuntu 分區。
   如果這是 Ubuntu 分區，您將看到 Ubuntu 文件夾，
   包括 lost+found/、home/、boot/ 和 vmlinuz 和 initrd.img。
   將此地址用作下一條命令的第一部分。

ls (hdX,Y)/boot/grub- 應該顯示幾十個 *.mod 文件。這是您要查找的文件夾。    # Normal location of the Grub 2 modules.
                      如果找不到模塊，請嘗試備用位置：ls (hdX,Y)/usr/lib/grub/i386-pc

```
2. 加載模塊。
```
set prefix=(hdX,Y)/<path to modules>
```
此命令必須正確指向包含 GRUB 模塊的文件夾。地址應該是上一節中顯示模塊的地址。
例子：
```
set prefix=(hd0,5)/boot/grub 
set prefix=(hd1,1)/usr/lib/grub/i386-pc
```
* 加載模塊：
```
insmod linux
insmod loopback
insmod iso9660
insmod fat        # If ISO is located on fat16 or fat32 formatted partition.
insmod ntfs       # If ISO is located on an NTFS formatted partition.
insmod nftscomp   # If NTFS compression is used on the partition. Load if you aren't sure.
```
* “找不到文件”錯誤意味著前綴中的路徑不正確或特定模塊不存在。可以使用 set 命令查看前綴設置。使用正確的路徑重新運行“set prefix=”命令。

3. 找到 Ubuntu ISO 文件。

使用 ls 命令的組合，找到 Ubuntu ISO 映像。

4. 創建環回設備。
```
loopback loop (hdX,Y)/<path to ISO>/<ISO-name.iso>
```
* 例子：
```
loopback loop (hd1,1)/path/to/ubuntu-10.04.1-desktop-i386.iso
```
5. 加載 Linux 內核和 initrd 映像
```
set root=(loop)
linux /casper/vmlinuz boot=casper iso-scan/filename=/<ISO-name.iso> noprompt noeject
initrd /casper/initrd.lz
```
* 如果 ISO 的路徑或文件名不正確，引導將在 BusyBox 屏幕停止並產生一條消息，指出“無法打開 /dev/sr0：未找到介質”。
* 注意：如果 ISO 文件不在 / 文件夾中，請將路徑包含在 iso-scan/filename= entry. 見第二個例子。
* 例子：
```
linux /casper/vmlinuz boot=casper iso-scan/filename=/ubuntu-10.04.1-desktop-i386.iso
linux /casper/vmlinuz boot=casper iso-scan/filename=/my-iso/ubuntu-10.04.1-desktop-i386.iso
```
6.開機。
應該是這樣的。如果命令在沒有任何消息/錯誤的情況下運行，則按照輸入的方式接受命令。現在是時候啟動了：
```
boot
```








***


## 參考
```
找到引导文件所在位置，比如在(hd0,5)。
输出以下指令

set root=(hd0,5)
set prefix=(hd0,5)/boot/grub
insmod normal
normal

复制代码这一步来设置引导文件的位置。
如果还是不行，尝试以下指令

linux (hd0,5)/vmlinuz root=/dev/sda5
initrd (hd0,5)/initrd.img
boot

```

* ls (hd0)
```
Device hd0: No known filesystem detected - Select size 512B - Total size
975585280kiB
```
```
1KiB = 1024Byte
1KB =1000Byte
```
```
ls /boot/grub/grub.cfg

```

## boot loader V.S boot manager

```
現在的boot loader程式通常也會是boot manager了，也就是他能管理partition來load不同的kernel，作不同的系統開機。
一般還有光碟跟網路pxeboot，光碟很像一般的硬碟，標準是[El Torito]，
也就是在特定的LBA上去讀boot loader，pxeboot為網卡上的rom firmware裡面藏有程式，電腦硬體開機後，
會去把週邊設備上的firmware load到記憶體中執行，然後向網路發出DHCP request，
並獲得ip以及DHCP option中的tftpserver跟bootfile。然後再對TFTP server要求bootfile。
所以一般boot loader都會提供不同boot device的boot loader，我們只要想辦法讓系統抓到他們就好。
```


## GRUB 2 命令 Shell
```
GRUB 2 命令 shell 就和舊版 GRUB 的 shell 一樣強大。你可以用它來找開機映像、核心、root 檔案系統。
事實上，它允許你在本地機器上擁有所有檔案系統的存取權，而不需理會權限或其他保護措施。
雖然有些人可能視此為安全漏洞，但就像一句老 Unix 格言所說的，誰擁有實體存取就等於擁有機器。

當你在 grub> 提示符下，你可以使用許多類似其他命令 shell 的功能，像是歷史命令與 tab 鍵的自動完成。
grub rescue> 限制較多，不提供上述兩項功能。

在 GRUB 指令列上做些實驗是很安全的，因為更動都不是永久性的。如果你已經看到 grub> 或 grub rescue>，表示你已經準備好了
```

* 你應該執行的第一個指令是啟動分頁，為的是分頁顯示過長的指令輸出：
```
grub> set pager=1
```
在等號兩邊不能有空格。現在讓我們做點小小探索。**輸入 ls 來列出 GRUB 能看到的所有分割區：**
```
grub> ls
(hd0) (hd0,msdos2) (hd0,msdos1)
```
這些 msdos 代表什麼？這表示這個系統有舊的 MS-DOS 分割表，而不是新的 Globally Unique Identifiers 分割表 (GPT)。

如果你用的是 GPT，它會顯示 (hd0,gpt1)。現在讓我們多探查一番。**使用 ls 指令來看你系統上有哪些檔案：**

```
grub> ls (hd0,1)/
lost+found/ bin/ boot/ cdrom/ dev/ etc/ home/  lib/
lib64/ media/ mnt/ opt/ proc/ root/ run/ sbin/ 
srv/ sys/ tmp/ usr/ var/ vmlinuz vmlinuz.old 
initrd.img initrd.img.old
```
好哇，我們找到 root 檔案系統了。你可以省略 msdos 與 gpt 的標籤。如果你省略斜線，則會顯示分割區的資訊。**你可以用 cat 指令讀取系統上的任何檔案：**
```
grub> cat (hd0,1)/etc/issue
Ubuntu 14.04 LTS \n \l
```
讀取 /etc/issue 能幫助在多重開機系統上辨識你的各個 Linux。

## 從 grub> 開機
以下是如何從 grub> 提示符上設定開機檔案並開啓系統。我們從 ls 指令執行得知 (hd0,1) 上有個 Linux 的 root 檔案系統，你可以繼續搜尋直到你確認 /boot/grub 在哪裡。接著執行以下指令，以使用你的 root 分割區、核心、initrd 映像：
```
grub> set root=(hd0,1)
grub> linux /boot/vmlinuz-3.13.0-29-generic root=/dev/sda1
grub> initrd /boot/initrd.img-3.13.0-29-generic
grub> boot
```
第一行設定 root 檔案系統所在的分割區。第二行告訴 GRUB 你想要使用的核心。只要輸入 /boot/vmli 並使用 tab 鍵自動完成填滿路徑。輸入 root=/dev/sdX 來設定 root 檔案系統的位置。沒錯，這看起來有些多餘，不過如果你沒指定，你會得到核心 panic 錯誤。如何得知正確的分割區？hd0,1 = /dev/sda1、hd1,1 = /dev/sdb1、hd3,2 = /dev/sdd2。剩下的你應該能類推出來。

第三行是設定 initrd 檔案，跟核心必須是同樣的版本號。

第四行是進行開機。

在某些 Linux 系統上，目前的核心與 initrd 會被符號連接到 root 檔案系統的最上層：
```
$ ls -l /
vmlinuz -> boot/vmlinuz-3.13.0-29-generic
initrd.img -> boot/initrd.img-3.13.0-29-generic
```
因此你可以在 grub> 這樣開機：
```
grub> set root=(hd0,1)
grub> linux /vmlinuz root=/dev/sda1
grub> initrd /initrd.img
grub> boot
```

## 指定光碟開機(簡易流程)
```
1.查詢
ls
(hd0) (cd0)

ls(hd0)/

# 查詢開機磁區檔
ls (hd0)/boot/grub

2.載入模組

## 指向包含 GRUB 模塊的文件夾
set prefix=(hd0)/boot/grub

## 加載模組
insmod linux
insmod loopback
insmod iso9660
insmod fat        # If ISO is located on fat16 or fat32 formatted partition.
insmod ntfs       # If ISO is located on an NTFS formatted partition.
insmod nftscomp   # If NTFS compression is used on the partition. Load if you aren't sure.

3.找到 Ubuntu ISO 檔
使用 ls 指令查找

4.創建環回設備 
loopback loop (hdX,Y)/<path to ISO>/<ISO-name.iso>
loopback loop (hd1,1)/path/to/ubuntu-10.04.1-desktop-i386.iso

5.加載 Linux 內核和 initrd 映像
set root=(loop)
linux /casper/vmlinuz boot=casper iso-scan/filename=/<ISO-name.iso> noprompt noeject
initrd /casper/initrd.lz

6.開機
boot
```


## 相關指令說明

* Linux insmod（英文全拼：install module）命令用于载入模块。

Linux有许多功能是通过模块的方式，在需要时才载入kernel。如此可使kernel较为精简，进而提高效率，以及保有较大的弹性。这类可载入的模块，通常是设备驱动程序。

* ISO 9660，也被一些硬體和軟體供應商稱作CDFS（光碟檔案系統）或[ECMA](https://zh.wikipedia.org/wiki/Ecma%E5%9B%BD%E9%99%85)-119，是一個為[光碟](https://zh.wikipedia.org/wiki/%E5%85%89%E7%9B%98)媒介發布的[檔案系統](https://zh.wikipedia.org/wiki/%E6%96%87%E4%BB%B6%E7%B3%BB%E7%BB%9F)