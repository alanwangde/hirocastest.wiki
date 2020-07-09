1. **查看版本**
* select version()
2. **访问权限**
* grant all privileges on \*.\* to 'root'@'192.168.136.1' identified by '123456' with grant option;
* flush privileges;
3. **查看连接**
* show processlist;
4. **事务隔离级别**
* show variables like '%tx_isolation%';
5. **锁等待超时阈值**
* show variables like '%innodb_lock_wait_timeout%';
6. **MySQL 状态**
* show status;