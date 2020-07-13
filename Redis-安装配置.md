1. **下载Redis**
* #下载Redis
* wget http://download.redis.io/releases/redis-4.0.10.tar.gz
* #安装wget
* yum install wget
* yum install gcc 选作;
2. **编译安装**
* tar -zxvf redis-4.0.10.tar.gz
* cd redis-4.0.10
* make MALLOC=libc
* make install