1. **下载源码并解压**
* wget https://nginx.org/download/nginx-1.14.0.tar.gz
* tar -zxvf nginx-1.14.0.tar.gz
2. **进入解压目录中执行编译安装**
* cd nginx-1.14.0
* ./configure
* make
* make install
3. **找到 Nginx 安装目录,执行 sbin 目录下的 nginx 文件启动 nginx**
* /usr/local/nginx/sbin/nginx
4. **进入 Nginx 安装目录修改配置文件**
* vi /usr/local/nginx/conf/nginx.conf
5. **重启 Nginx**
* /usr/local/nginx/sbin/nginx -s reload