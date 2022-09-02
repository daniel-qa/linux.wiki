## 修改 www-data 
```
usermod -u 1000 www-data
groupmod -g 1000 www-data
```
```
# find / -user 33-exec chown -h www-data {} \;
# find / -group 33 -exec chgrp -h www-data {} \;
```
修改用户uid和组gid的命令分别是 **usermod 和 groupmod**，

思路很简单。先使用usermod修改用户的uid，然后使用groupmod修改组的gid，

最后使用chown和chgrp命令修改原来用户文件和目录的属主属组。

例如测试用户foo和测试组foo。
```
foo old UID: 1005
foo new UID: 2005
foo old GID: 2000
foo new GID: 3000
```
命令：

1、修改foo用户的uid
```
# usermod -u 2005 foo
```
2、修改foo组的gid
```
# groupmod -g 3000 foo
```

3、foo用户的家目录下面的文件属主和属组会在1、2命令执行后自动修改成新的uid、
 
  gid对应的属主属组，但是其他文件目录需要手动修改。手动修改的命令也比较简单。

```
# find / -user 1005 -exec chown -h foo {} \;
# find / -group 2000 -exec chgrp -h foo {} \;
```
这样用户和组的uid、gid就修改好了。可以用id命令看下是否修改的如我们所愿。
```
# ls -l /home/foo/
# id -u foo
# id -g foo
# grep foo /etc/passwd
# grep foo /etc/group
```