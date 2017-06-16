报错信息如下：
zabbix_agentd[20529]:canot create Semaphore:[28] No space left on device
zabbix_agentd[20529]:unable to create mutex for log file



Semaphore 不足导致zabbix agent启动失败原因

有的组件占用Semaphore 比较大 比如（HA）,导致Semaphore不足 

现在欧拉系统的默认值是kernel.sem = 250         256000     32     1024  (查看方式 sysctl -a | grep kernel.sem)

可以采用如下方式修改默认值

vi /etc/sysctl.conf

添加 kernel.sem=500 64000 64 256

执行sysctl –p 生效
