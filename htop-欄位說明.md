https://medium.com/starbugs/do-you-understand-htop-ffb72b3d5629

* 查看指定用户的cpu使用率。

可以使用如下命令。
```
top -u root
```
## CPU

首先來說說最重要的 CPU，在 htop 最上方會列出各 CPU 的使用率，值得注意的是這邊**顯示的是 CPU 的邏輯核心數**，譬如說你的電腦有**四核心八執行緒**，意思是同時可以**執行八個 thread**，那這邊就會**顯示八個 CPU 哦**～

![](https://github.com/daniel-qa/linux/blob/master/PIC/htop-cpu.png?raw=true)

另外不知道有沒有人發現這個使用率的 bar 包含了紅色跟綠色，有時甚至還會有藍色，那其實是有意義的哦：

* **紅色**: 代表的是 kernel thread 佔用的 CPU，像是系統需要自動做 process scheduling、memory management 等等，是整個系統中最重要、優先權也最高的任務

* **綠色**: 代表的是 normal priority thread，排程的優先權比 kernel thread 低一些，一般來說使用者執行的程式如果沒有特別調優先權的話，都會歸在這一類

* **藍色**: 的話就是 low priority thread，因為優先權比較低，分配到的 CPU 自然也比較少，適合「我 ok，你先跑」那類比較無關緊要的 process，如果 CPU 已經被操到快不行了，或是 memory 真的不夠用了，第一個殺掉的也是這類 process


## Memory & Swap

緊接在 CPU 下面的是 memory 跟 swap 的使用量，memory 這邊應該大家都看得懂，值得一提的是他的顏色也是有意義的：

![](https://github.com/daniel-qa/linux/blob/master/PIC/htop-Mem&Swp.png?raw=true)

**綠色:** 指的是被 process 佔用的記憶體，譬如說你開的瀏覽器、VSCode、終端機等等程式，還有正在執行的 htop 都算是這一類

**藍色:** 則是 **buffer pages**，他是用來儲存一些 metadata。譬如說當你第一次執行 ls -l 時系統會去硬碟撈看這個資料夾有哪些檔案、每個檔案的權限等等，然後幫你存在 buffer pages，當你短時間內再執行 ls -l 時就不用再進入硬碟（因為硬碟很慢），直接從 buffer 拿即可

**橘色:** 的 cache pages 跟 buffer 很像，只不過 buffer 存的是 metadata，而 **cache 存的是檔案內容**。像你第一次下 cat index.js 時就會把內容讀取到 cache pages，如果你 cat 之後發現程式碼太長，決定先看前十行就好了，那再下 head -n 10 index.js 就會從 cache pages 直接讀取
這也代表說記憶體使用量並非越低越好，畢竟閒在那邊也沒啥用，不如讓系統把閒置的部分拿去當 buffer 跟 cache，讀取時能不碰硬碟就不碰硬碟，才可以讓程式執行得更快