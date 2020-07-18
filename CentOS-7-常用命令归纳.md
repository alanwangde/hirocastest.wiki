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

2. **查找文件里符合条件的字符串**
* grep test *file 在当前目录中,查找后缀有 file 字样的文件中包含 test 字符串的文件,并打印出该字符串的行;
3. **对文本进行较复杂格式处理**
* awk -F 

    -F相当于内置变量FS,指定分割字符;
* ip link | grep -E '^[0-9]' | awk -F: '{print $2}'

    -F使用":"分割
4. **关闭防火墙**
* systemctl stop firewalld.service
* systemctl disable firewalld.service 禁止防火墙开机启动
* server iptables stop
5. **禁止4567端口通信**
* iptables -A INPUT -p tcp --sport 4567 -j DROP
* iptables -A INPUT -p tcp --dport 4567 -j DROP
6. **已使用网络端口**
* netstat -ntlp
7. **显示或设置网络设备**
* ip addr show 显示网卡IP信息;
* ip addr add 192.168.0.1/24 dev eth0 设置eth0网卡IP地址192.168.0.1
8. **设置网络设备的状态,或是显示目前的设置**
* ifconfig 显示网络设备信息
9. **删除**
* rm -rf -r表示递归地处理文件,即处理该目录及其所有子目录下符合条件的文件;-f则是无提示强制删除;
10. **设置域名解析**
* /etc/hosts
11. **配置网络**
* /etc/sysconfig/network-scripts/ifcfg-ens33
12. **下载**
* yum install wget 安装 wget;wget是Linux中的一个下载文件的工具;
* wget http://download.redis.io/releases/redis-4.0.10.tar.gz 下载 redis;
13. **修改相关文件的权限**
* chown -R mysql:mysql /var/run/mariadb/

    将/var/run/mariadb/目录下的所有文件与子目录的拥有者皆设为 mysql;群体的使用者 mysql;

    只有系统管理员 root 才有这样的权限
14. **赋予文件可执行权限**
* chmod 755 tuning-primer.sh

    chmod abc file 其中a,b,c各为一个数字,分别表示User、Group、及Other的权限;

    r=4,w=2,x=1; r 表示可读取, w 表示可写入, x 表示可执行;

    若要rwx属性则4+2+1=7;若要rw-属性则4+2=6;若要r-x属性则4+1=5;
15. **启动 Spring Boot 项目**
* nohup java -jar session-0.0.1-SNAPSHOT.jar --server.port=8080 &

    nohup 表示不挂断程序运行,即当终端窗口关闭后,程序依然在后台运行;最后的 & 表示让程序在后台运行;
* nohup /root/test.sh > runoob.log 2>&1 &

    2>&1 解释:将标准错误 2 重定向到标准输出 &1 ,标准输出 &1 再被重定向输入到 runoob.log 文件中;

    0 – stdin (standard input,标准输入);1 – stdout (standard output,标准输出);2 – stderr (standard error,标准错误输出);
16. **前端软件包管理器**
* yum install haproxy 安装 haproxy;
* yum install rsyslog -y

    -y当安装过程提示选择全部为"yes";
17. **为文件或目录改名、或将文件或目录移入其它位置**
* mv /etc/yum.repos.d/CentOS-Base.repo /etc/yum.repos.d/CentOS-Base.repo.backup 

    将文件 CentOS-Base.repo 更名为 CentOS-Base.repo.backup
* mv mongodb-linux-x86_64-4.0.0 mongodb 修改文件夹名称

    mv 目录名 目录名

    目标目录已存在,将源目录移动到目标目录;目标目录不存在则改名
18. **管理套件**
* rpm -hvi dejagnu-1.4.2-10.noarch.rpm 安装软件
* rpm -ivh --nodeps rabbitmq-server-3.7.4-1.el7.noarch.rpm

    -i 显示套件的相关信息;-v 显示指令执行过程;-h 套件安装时列出标记;

    --nodeps 不验证套件档的相互关联性;
* rpm -e rabbitmq-server-3.7.4-1.el7.noarch

    -e 删除指定的套件;
19. **修改文件或者目录的时间属性,包括存取时间和更改时间**
* touch file 在当前目录下,创建一个空白文件file;如果文件不存在,则将创建一个新的空白文件;
20. **在线帮助命令**
* man df 查看df命令的使用语法，参数等;

    man是manual(操作说明)的简写;
21. **连接文件并打印到标准输出设备上**
* cat /etc/hosts
* cat -n textfile1 > textfile2 把 textfile1 的文档内容加上行号后输入 textfile2 这个文档里;
22. **shell 指令 echo**
* 与 PHP 的 echo 指令类似,都是用于字符串的输出;
23. **修改文件描述符65535以达到tcp的最大连接数**
* #vim /etc/security/limits.conf
* \* soft nofile 65535
* \* hard nofile 65535
* #vim /etc/sysctl.conf
* fs.file-max=655350
* net.ipv4.ip_local_port_range = 1025 65000
* net.ipv4.tcp_tw_reuse = 1
* #修改完毕后,通过reboot重启服务器使之生效
24. **建立、还原备份文件**
* tar -xzvf oneproxy-rhel6-linux64-v5.8-ga.tar.gz 解压文件
* tar zxvf mariadb-galera-10.0.22-linux-x86_64.tar.gz -C /usr/local/

    -C 目的目录,切换到指定的目录
25. **解压缩zip文件**
* unzip MySQLdb-python.zip
26. **列出目前工作目录所含之文件及子目录**
* ls -AF 列出目前工作目录下所有文件及目录;目录于名称后加"/",可执行档于名称后加"*";
27. **修改环境变量**
* #vim /root/.bash_profile
* PATH=/usr/local/mysql/bin:$PATH:$HOME/bin:/usr/local/bin
* #source /root/.bash_profile
* #which mysql
* /usr/local/mysql/bin/mysql
28. **安装服务**
* vim /etc/services
* Galera_Cluster_check 13306/tcp # Galera_Cluster_check
29. **建立链接**
* ln -s log2013.log link2013 给文件创建软链接,为log2013.log文件创建软链接link2013;
30. **复制文件或目录**
* cp -a * /usr/bin

    -a在复制目录时使用,它保留链接、文件属性,并复制目录下的所有内容;
* cp –r test/ newtest 将当前目录"test/"下的所有文件复制到新目录"newtest"下;

    -r若给出的源文件是一个目录文件,此时将复制该目录下所有的子目录和文件;
* cp -rf php/* /var/www/html/htdocs/

    -f覆盖已经存在的目标文件而不给出提示;
31. **安全的远程文件拷贝**
* scp local_file remote_ip:remote_folder
* scp /usr/local/lepus/client/mysql/lepus_slowquery.sh root@192.168.111.78:/usr/local/sbin
32. **结束进程**
* kill -9 123456 彻底杀死进程;