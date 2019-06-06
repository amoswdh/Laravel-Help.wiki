# 打开配置文件

``` php
vim /etc/supervisord.conf
```
<p>这里把所有的 /tmp 路径改掉，</p>
<p> /tmp/supervisor.sock 改成 /var/run/supervisor.sock，</p>
<p> /tmp/supervisord.log 改成 /var/log/supervisor.log，</p>
<p> /tmp/supervisord.pid 改成 /var/run/supervisor.pid</p>


# 要不容易被 linux 自动清掉

## 修改权限
``` php
sudo chmod 777 /var/run  
sudo chmod 777 /var/log
```
<p>
如果没改，启动报错</p>
<p>IOError: [Errno 13] Permission denied: '/var/log/supervisord.log'</p>

# 创建 supervisor.sock

``` php
sudo touch /var/run/supervisor.sock
sudo chmod 777 /var/run/supervisor.sock
```
<p>
启动 supervisord ，注意 stop 之前的实例或杀死进程
</p>

``` php
supervisord
```

### 重启

``` php
ps -ef|grep supervisor
```

### 把 supervisor 相关的进程都杀掉

``` php
kill -9 $(ps -ef|grep supervisor | awk '{print $2}')
```
<p>
或者
</p>

``` php
kill -9 `ps -ef|grep supervisor | awk '{print $2}'`
```

### 查询端口号占用

``` php
netstat -tunlp|grep 5980
```