1. **安装 Erlang 环境**
* #下载安装包
* wget http://erlang.org/download/otp_src_21.0.tar.gz
* #解压文件
* tar -zxvf otp_src_21.0.tar.gz
* cd otp_src_21.0
* #编译
* ./otp_build autoconf
* ./configure
* make
* #安装
* make install
* #检验
* erl
2. **yum 仓库中默认的 Erlang 版本较低,将最新的 Erlang 包添加到 yum 源中**
* vi /etc/yum.repos.d/rabbitmq-erlang.repo

    [rabbitmq-erlang]

    name=rabbitmq-erlang

    baseurl=https://dl.bintray.com/rabbitmq/rpm/erlang/21/el/7

    gpgcheck=1

    gpgkey=https://dl.bintray.com/rabbitmq/Keys/rabbitmq-release-signing-key.asc

    repo_gpgcheck=0

    enabled=1

* yum clean all
* yum makecache
3. **安装 RabbitMQ**
* wget https://dl.bintray.com/rabbitmq/all/rabbitmq-server/3.7.7/rabbitmq-server-3.7.7-1.el7.noarch.rpm
* yum install rabbitmq-server-3.7.7-1.el7.noarch.rpm
* yum install socat 选作
4. **Erlang RPM**
* wget https://github.com/rabbitmq/erlang-rpm/releases/download/v21.0.9/erlang-21.0.9-1.el7.centos.x86_64.rpm
* yum install erlang-21.0.9-1.el7.centos.x86_64.rpm
5. **启动 RabbitMQ 并进行用户管理**
* #启动
* service rabbitmq-server start
* #查看状态
* rabbitmqctl status
* #开启 web 插件
* rabbitmq-plugins enable rabbitmq_management
* #重启
* service rabbitmq-server restart
* #添加一个用户名为 sang,密码为123的用户
* rabbitmqctl add_user sang 123
* #设置 sang 用户的角色为管理员
* rabbitmqctl set_user_tags sang administrator
* #配置 sang 用户可以远程登录
* rabbitmqctl set_permissions -p / sang ".\*"".\*"".\*"
6. **远程登录**
* http://192.168.136.141:15672/