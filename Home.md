Welcome to the linux wiki!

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
