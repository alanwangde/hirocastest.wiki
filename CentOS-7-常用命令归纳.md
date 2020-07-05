1. **查看系统进程**
* ps -ef | grep mysql
2. **关闭防火墙**
* systemctl stop firewalld.service
* systemctl disable firewalld.service 禁止防火墙开机启动
* server iptables stop
3. **已使用网络端口**
* netstat -ntlp