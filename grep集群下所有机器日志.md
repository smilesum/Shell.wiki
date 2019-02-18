```
#host.txt存储集群内的机器列表
for i in `cat host.txt`; do echo $i && ssh -o  StrictHostChecking
```