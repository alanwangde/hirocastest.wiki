1. **CentOS 7 安装Docker**
* yum install docker
2. **启动**
* systemctl start docker
* systemctl restart docker #重启
3. **查看安装是否成功**
* docker info #查看Docker的情况
* docker --version #查看Docker的版本
4. **镜像**
* docker images #列出本机已有的镜像
* docker rmi ef663d0f1495 #通过IMAGE ID删除镜像
* docker rmi $(docker images -q) #删除所有镜像
5. **容器**
* docker ps #查看所有正在运行容器
* docker ps -a #查看所有容器
* docker ps -a -q #查看所有容器ID
* docker stop 4e37ba59efc1 #通过CONTAINER ID停止容器
* docker stop $(docker ps -a -q) #停止所有容器 
* docker rm $(docker ps -a -q) #删除所有容器
6. **编译生成Docker镜像**
* docker build -t test/central-server:1.0.1 --rm=true .
* docker build -t testnginx:0.0.1 .
7. **运行镜像**
* docker run -d -p 8080:8080 --name testWeb test/central-server:1.0.1
8. **管理容器**
* docker exec -it mycontainer bash
9. **查看日志**
* docker logs -f test_nginx001_1
* docker logs -f -t --since="2020-08-31" --tail=10 test_nginx001_1 #输出stdout日志
10. **运维**
* sudo docker save -o central-server.tar test/central-server:1.0.1 #导出镜像
* docker load -i central-server.tar #导入镜像
* docker top test_mysqldb_1 #查看容器test_mysqldb_1的进程信息
* for i in \` docker ps | grep Up | awk '{print $1}' \`; do echo \ && docker top $i; done #查看所有运行容器的进程信息
* docker system df #查询镜像、容器和本地卷(Local Volumes)等空间使用大户的空间占用情况
* docker system df -v #查看空间占用细节
* docker system prune #自动空间清理
11. **CentOS 7 安装Docker Compose**
* yum install -y epel-release
* yum install docker-compose
12. **在后台运行Docker容器组，将容器依次启动**
* docker-compose up -d
* docker-compose -p quickstart -f elk.yml up -d
* docker-compose -p quickstart -f elk.yml dowm
13. **Docker容器启动Jenkins**
* docker run -d -u root \\\
    -p 8080:8080 \\\
    -v /var/run/docker.sock:/var/run/docker.sock \\\
    -v $(which docker):/bin/docker \\\
    -v /var/jenkins_home:/var/jenkins_home \\\
    jenkins
* sestatus #查看selinux状态

    setenforce 0 #临时关闭

    永久关闭,可以修改配置文件/etc/selinux/config,将其中SELINUX设置为disabled,即SELINUX=disabled