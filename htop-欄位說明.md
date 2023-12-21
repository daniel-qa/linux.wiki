https://medium.com/starbugs/do-you-understand-htop-ffb72b3d5629

* CPU

首先來說說最重要的 CPU，在 htop 最上方會列出各 CPU 的使用率，值得注意的是這邊**顯示的是 CPU 的邏輯核心數**，譬如說你的電腦有**四核心八執行緒**，意思是同時可以**執行八個 thread**，那這邊就會**顯示八個 CPU 哦**～




另外不知道有沒有人發現這個使用率的 bar 包含了紅色跟綠色，有時甚至還會有藍色，那其實是有意義的哦：

* **紅色**: 代表的是 kernel thread 佔用的 CPU，像是系統需要自動做 process scheduling、memory management 等等，是整個系統中最重要、優先權也最高的任務

* **綠色**: 代表的是 normal priority thread，排程的優先權比 kernel thread 低一些，一般來說使用者執行的程式如果沒有特別調優先權的話，都會歸在這一類

* **藍色**: 的話就是 low priority thread，因為優先權比較低，分配到的 CPU 自然也比較少，適合「我 ok，你先跑」那類比較無關緊要的 process，如果 CPU 已經被操到快不行了，或是 memory 真的不夠用了，第一個殺掉的也是這類 process