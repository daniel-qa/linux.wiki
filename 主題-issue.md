# 主題 issue

## 清理空間

```
sudo apt clean


sudo apt autoremove


sudo rm -rf /tmp/*
```

* Ubuntu 中的系统日志文件通常位于 /var/log 目录下。你可以使用以下命令来清理这些日志文件：

```
sudo rm /var/log/*.log
```


* 检查大文件：使用du命令检查哪些文件或目录占用了大量空间，然后根据需要删除或移动它们。例如，要查找当前目录下最大的10个文件，你可以执行以下命令：

```
du -ah . | sort -rh | head -10
```