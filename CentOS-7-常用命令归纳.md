1. **查看系统进程**
* ps -ef | grep mysql

    ps 是进程查看命令;-e 除将内核进程以外所有进程的信息写到标准输出;-f 详细显示程序执行的路径;

    grep命令是查找,全称是Global Regular Expression Print,它能使用正则表达式搜索文本,并把匹配的行打印出来;

    中间的|是管道命令,是指ps与grep命令同时执行;

    UID    //用户ID、但输出的是用户名

    PID    //进程的ID

    PPID   //父进程ID

    C      //进程占用CPU的百分比

    STIME  //进程启动到现在的时间

    TTY    //该进程在那个终端上运行，若与终端无关，则显示? 若为pts/0等，则表示由网络连接主机进程

    TIME   //该进程实际使用CPU运行的时间

    CMD    //命令的名称和参数

2. **关闭防火墙**
* systemctl stop firewalld.service
* systemctl disable firewalld.service 禁止防火墙开机启动
* server iptables stop
3. **已使用网络端口**
* netstat -ntlp
4. **删除**
* rm -rf -r表示递归地处理文件,即处理该目录及其所有子目录下符合条件的文件;-f则是无提示强制删除;
5. **修改域名**
* /etc/hosts
6. **配置网络**
* /etc/sysconfig/network-scripts/ifcfg-ens33
7. **下载**
* yum install wget 安装 wget;wget是Linux中的一个下载文件的工具;
* wget http://download.redis.io/releases/redis-4.0.10.tar.gz 下载 redis;