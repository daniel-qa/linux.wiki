静态（Static）和动态（DHCP）配置在 netplan 的输出中会有一些差异。

**静态配置**（**Static Configuration**）是指手动分配网络接口的 **IP 地址、子网掩码、网关和 DNS 服务器**等信息，

而**动态配置**（**DHCP**）则是**通过 DHCP 服务器自动获取这些信息**。

下面是静态配置和 DHCP 配置的输出示例，以便进行比较：

* 静态配置输出示例：

```
2: enp3s0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 74:d4:35:06:f6:d5 brd ff:ff:ff:ff:ff:ff
    inet 192.168.0.212/24 brd 192.168.0.255 scope global enp3s0
       valid_lft forever preferred_lft forever
    inet6 fe80::76d4:35ff:fe06:f6d5/64 scope link
       valid_lft forever preferred_lft forever
```

* DHCP 配置输出示例：
```
2: enp3s0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 74:d4:35:06:f6:d5 brd ff:ff:ff:ff:ff:ff
    inet 192.168.0.212/24 brd 192.168.0.255 scope global dynamic enp3s0
       valid_lft 86400sec preferred_lft 86400sec
    inet6 fe80::76d4:35ff:fe06:f6d5/64 scope link
       valid_lft forever preferred_lft forever
```

可以看到，在静态配置中，IP 地址和子网掩码等信息是手动设置的，

而在动态配置中，IP 地址是通过 DHCP 服务器自动分配的，并且标记为 "**dynamic**"。

动态配置还可能包含有效期（**valid_lf**t）和首选期限（**preferred_lft**），表示 **IP 地址的租约有效期限**。


* 86400sec
```
86400秒等于24小时，这是一天的时间。在在DHCP配置中，通常租约的默认有效期是一天（24小时），
过期后客户端会尝试更新租约或重新获取新的租约。
```
