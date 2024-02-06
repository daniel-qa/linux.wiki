# ss

ss 是一个功能更强大和更现代的工具，可以用于查看套接字统计信息

* 显示所有 TCP 连接和 UDP 监听端口的详细信息。

```
ss -tulwn
```

-t: 仅显示 TCP 套接字信息。

-u: 仅显示 UDP 套接字信息。

-l: 仅显示监听（listening）套接字。

-w: 显示更详细的套接字信息。

-n: 以数字形式显示端口和 IP 地址。

```
如果只想查看监听 TCP 端口的信息，可以使用 ss -tln；
如果只想查看监听 UDP 端口的信息，可以使用 ss -uln。
```

* 查看佔用 80 port 的程式
```
lsof -i :80
```

> 被 sshd 佔用 80 port

```
COMMAND   PID USER   FD   TYPE     DEVICE SIZE/OFF NODE NAME
sshd    10875 root    3u  IPv4 3403845011      0t0  TCP *:http (LISTEN)
sshd    10875 root    4u  IPv6 3403845013      0t0  TCP *:http (LISTEN)
```

> 使 docker 佔用 80 port

```
COMMAND     PID USER   FD   TYPE    DEVICE SIZE/OFF NODE NAME
AliYunDun 23305 root   11u  IPv4 221170870      0t0  TCP HaBook-CN-IES3:39326->100.100.30.25:http (ESTABLISHED)
docker-pr 23592 root    4u  IPv4 236295721      0t0  TCP *:http (LISTEN)
docker-pr 23599 root    4u  IPv6 236295725      0t0  TCP *:http (LISTEN)
```


