## [系統相關](https://github.com/daniel-qa/linux/wiki/%E7%B3%BB%E7%B5%B1%E7%9B%B8%E9%97%9C)
## [Shell Script](https://github.com/daniel-qa/linux/tree/master/shell)

## [網路](https://github.com/daniel-qa/linux/wiki/%E7%B6%B2%E8%B7%AF) [#](https://linux.vbird.org/linux_server/centos6/0140networkcommand.php)

## [應用程式&工具](https://github.com/daniel-qa/linux/wiki/%E6%87%89%E7%94%A8%E7%A8%8B%E5%BC%8F&%E5%B7%A5%E5%85%B7)

## [裝置驅動](https://github.com/daniel-qa/linux/wiki/%E8%A3%9D%E7%BD%AE%E9%A9%85%E5%8B%95)

## [RAID](https://github.com/daniel-qa/linux/wiki/RAID)
## 檔案處理
* Cat 新增檔案
```
cat>> filename << EOF
```
* Ex
```
cat >> 123.txt  << EOF
abc
test
EOF
```
* 多行檔案
```
RUN echo "#!/bin/bash" >> /start.sh && \
    echo "service nginx start" >> /start.sh && \
    echo "/bin/bash" >> /start.sh
```

```
RUN echo "# Virtualenvwrapper configuration." >> /home/docker/.bashrc && \
    echo "export WORKON_HOME=\$HOME/.virtualenvs" >> /home/docker/.bashrc && \
    echo "export PROJECT_HOME=\$HOME/Devel" >> /home/docker/.bashrc && \
    echo "source /usr/local/bin/virtualenvwrapper.sh" >> /home/docker/.bashrc
```
