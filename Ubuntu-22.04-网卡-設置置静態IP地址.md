
### Ubuntu 22.04 設定靜態IP

* /etc/netplan/00-installer-config.yaml
```
# This is the network config written by 'subiquity'
network:
  version: 2
  ethernets:
    enp0s31f6:
      dhcp4: false
      addresses: [192.168.1.217/24]
      routes:
      - to: default
        via: 192.168.1.254
      nameservers:
        addresses: [1.1.1.1,8.8.8.8]


#network:
#  ethernets:
#    enp0s31f6:
#      dhcp4: true
#  version: 2
```
* **重启动服务**
```
sudo netplan apply
```
P.S 會抓取/etc/netplan/目錄下所有 .yml 的檔案進行網路設定



### 問題排除

* 重啟後異常
```
** (generate:1456): WARNING **: 02:08:41.118: Permissions for /etc/netplan/00-installer-config.yaml are too open. 
Netplan configuration should NOT be accessible by others.

WARNING:root:Cannot call Open vSwitch: ovsdb-server.service is not running.
```

==> **chmod 600 /etc/netplan/your_config_file.yaml** 應該可以解決你的問題。對警告中列出的每個 netplan 檔案執行此操作。


***

https://blog.51cto.com/u_64214/6108621

**先查看下网卡信息**
```
1.查看网卡信息、
（eno8303eno8303是我插网线的网口 每个人的不一样 看你自己的）
ip add
 如下
 
1: lo: 
2: enp1s0f0: 
3: enp1s0f1: 
4: enp1s0f2: 
5: enp1s0f3: 
6: eno8303: 
    altname enp4s0f0
    inet 10.10.204.15/24 brd 10.10.204.255 scope global eno8303

7: eno8403: 
```

```
设置固定IP地址

1.编辑配置文件
sudo vim /etc/netplan/00-installer-config.yaml

如下
# This is the network config written by 'subiquity'
network:
  ethernets:
    eno8303:
      dhcp4: false
      addresses:
              - 10.10.204.15/24
      routes:
              - to: default
                via: 10.10.204.1
      nameservers:
           addresses: [202.106.0.20,114.114.114.114]
    eno8403:
      dhcp4: true
    enp1s0f0:
      dhcp4: true
    enp1s0f1:
      dhcp4: true
    enp1s0f2:
      dhcp4: true
    enp1s0f3:
      dhcp4: true
  version: 2
  
  
  2.重启动服务
sudo netplan apply

```
* 重啟網路指令

systemctl restart [NetworkManager](https://so.csdn.net/so/search?q=NetworkManager&spm=1001.2101.3001.7020).service


p.s  dhcp4: false => 動態取得 IP，記得要關掉，不然會自動多抓一組新的 ip 位置

***

* gateway4 已經不在使用，新的設定是使用 routes ：

下面是範例
```
# This is the network config written by 'subiquity'
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: false
      addresses: [192.168.0.50/24]
      routes:
      - to: default
        via: 192.168.0.1
      nameservers:
        addresses: [1.1.1.1,8.8.8.8]
```       
再次使用命令讓新設定的 IP 生效。

$ sudo **netplan apply**

執行後就完全不會跳出警告訊息了


### 檢查網路環境
* 查詢是否有非指定的 Getway ，一般是之前 DHCP 時產生的

```
route n

ip route show
```

* 新增路由 [#](https://www.joshua317.com/article/236)
```
# 1.添加默认路由信息，其中172.21.0.1是网关地址。
# ip route add default via 172.21.0.1  dev eth0
# 或者
# route add default gw 172.21.0.1
```

* 刪除路由
```
 1.删除默认路由信息
# ip route del default via 172.21.0.1 dev eth0

# 2.删除网络路由
# route del -net 172.2.1.0/24 netmask 255.255.255.0 dev eth0
# 或者简写
# route add -net 172.2.1.0/24  dev eth0

# 3.删除主机的路由
# route del  -host 172.2.0.64/32 dev eth0
# 或者
# route del -host 172.21.0.64 dev eth0
```
```
#删除完后，需要重启网络
# systemctl restart network

#查看路由信息
# route -n
```