# 90 机器启动所有进程
## 准备工作
- 挂载nas
```bash
sudo mount -t nfs -o rw 192.168.200.89:/volume1/LINUXNFS /mnt/nas
```
- 加路由
```bash
sudo route add -net 192.168.0.0/16 gw 192.168.200.254
```
## 启动进程
- supervisor 
```
cd ~/projects/supervisor
supervisord # 启动
supervisorctl status # 查看所有进程
```
- jay-cluster相关程序
```
supervisorctl start zookeeper
supervisorctl start kafka
supervisorctl start redis
supervisorctl start kafkamonitor
supervisorctl start image_dispatch
supervisorctl start image_convert
supervisorctl start dumptomongodb
```
- recognize_captcha（验证码转发程序）
```
supervisorctl start recognize_captcha
supervisorctl start recognize_captcha_joma
```
- downloader_cluster（分布式下载器）
  - 执行以下命令，某些树莓派有可能失败，原因一般都是nas没有挂成功，可以登陆相关树莓派然后挂载nas后重复以下步骤。
```
exec-cmd ssh --host-file /home/longen/projects/exec_cmd start_supervisor # 启动所有树莓派上的supervisor
exec-cmd ssh --host-file /home/longen/projects/exec_cmd restart_convert # 重启 download_cluster
```
- statistics（任务统计系统） uwsgi 启动方式
```
supervisorctl start statistic_task
```
- elk
```
supervisorctl start kibana
supervisorctl start logstash
supervisorctl start elasticsearch
```
- deer（图片去重） 程序 启动方式
```
supervisorctl start deer
```
# 其它主机进程
## 192.168.200.123 jomashop专用验证码引擎
- 登陆123
```
screen -dmS jomashop
screen -r jomashop
scrapy crawl jomashop
```
## docker启动
- 分别登陆所有 docker机器, 86, 87, 90，通过screen 启动docker进程
```
screen -dmS docker
screen -r docker ps
sudo docker daemon -H tcp://0.0.0.0:2375 -H unix:///var/run/docker.sock  --cluster-store=consul://192.168.200.90:8500 --cluster-advertise=192.168.200.{对应主机的ip地址}:2375

```
- 登陆192.168.200.90:8080， 重启所有进程
- 可能出问题如下：
  - 启动所有进程失败，可能是因为没有挂上nas，挂上nas即可 
  - 无法正常显示某一主机，使用docker ps, 查到相应id 然后 docker restart {id} 