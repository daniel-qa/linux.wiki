https://docs.oracle.com/zh-tw/learn/ol-nmcli/index.html#introduction


引導您 Oracle Linux CLI 公用程式 (nmcli 和 ip) 搭配使用，以監督及管理網路裝置和連線。

Linux 是透過軟體配置檔及系統中的實體網路裝置來處理網路通訊。每個實體網路裝置都有相關的配置檔案 (名稱為 ifcfg-<interface>)，位於 /etc/sysconfig/network-scripts 目錄中。



**NetworkManager** 包含一個指令行公用程式 **nmcli**，可用來建立、顯示、編輯、刪除、啟用和停用網路連線，以及控制和顯示網路裝置狀態。

**ip** 是顯示及操控網路裝置、網路路由以及通道的另一個公用程式。

### nmcli

> 使用 nmcli general 物件命令顯示整體網路狀態及執行作業。

* 輸入 nmcli d status 來驗證連線，其中 d 是裝置命令的縮寫。
```
nmcli d status
```
此指令會在 connected 狀態中顯示 ens5。

* 執行不含引數的 nmcli networking 命令，以顯示網路狀態。
```
nmcli networking

nmcli networking off 指令會停用所有已啟用裝置的網路功能。
nmcli networking on 指令讓網路連接至所有已啟用的裝置。
```

* 執行 ping -c 3 -I ens5 命令，後面接著先前使用的 IP 位址，例如 10.0.0.155
```
ping -c 3 -I ens5 <PRIVATE_IP_ADDRESS_OF_COMPUTE_INSTANCE

ping -c 3 -I enp0s31f6 192.168.1.217
```
-c 只會傳送三個封包，然後 -I 參數可確保封包出現在 ens5 介面。

### IP
> 使用 ip 公用程式來設定網路介面
> 您需要更高的權限才能使用 ip 公用程式。請務必注意，使用 ip 指令進行的任何網路變更，不會在系統重新啟動時持續。

執行 ip link show 指令以識別現有的網路裝置。

* ip link show
```
show 指令是 ip link 物件的預設值，因此不需要。
輸出識別三個網路裝置，即兩個乙太網路裝置 (ens3 和 ens5)。
另外還有一個回送裝置 (lo)。
輸出會列出與上一個練習中 nmcli device status 相同的裝置
```
執行 ip addr show 指令以識別現有的網路裝置。

* ip addr
```
show 指令也是 ip addr 的預設值。它會顯示與 ip link 相同的資訊，但包含 IP 位址
```

* 執行 ip addr add 命令，將第二個 IP 位址新增至 ens5。
```
ip addr add 10.1.1.1/24 dev ens5
```

* 執行 ip addr show 指令以顯示 ens5 裝置。將裝置指定為引數時，必須使用 show 指令。
```
ip addr show ens5
```
裝置目前有兩個 IP 位址。

執行 ip addr del 指令，從 ens5 刪除 IP 位址。
```
ip addr del 10.1.1.1/24 dev ens5
```
```
ip addr del 192.168.0.2/24 dev enp0s31f6
```
再次執行 ip addr show 指令來顯示 ens5 裝置。