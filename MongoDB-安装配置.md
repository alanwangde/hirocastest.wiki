1. **下载 MongoDB**
* wget https://fastdl.mongodb.org/linux/mongodb-linux-x86_64-4.0.0.tgz
2. **解压,并将解压后的文件夹重命名为 mongodb**
* tar -zxvf mongodb-linux-x86_64-4.0.0.tgz
* mv mongodb-linux-x86_64-4.0.0 mongodb
3. **配置 MongoDB**
* #进入 mongodb 目录下,新建两个文件夹 db 和 logs,分别用来保存数据和日志

    cd mongodb

    mkdir db

    mkdir logs
* #进入 bin 目录下,新建 mongodb 配置文件 mongo.conf
* vi mongo.conf

    dbpath=/opt/mongodb/db

    logpath=/opt/mongodb/logs/mongodb.log

    port=27017

    fork=true
4. **启动 MongoDB**
* ./mongod -f mongo.conf --bind_ip_all
* #在 bin 目录下执行 mongo 命令,进入 MongoDB 控制台
* ./mongo
* db.version()

    如果能看到 MongoDB 的版本号,表示安装成功