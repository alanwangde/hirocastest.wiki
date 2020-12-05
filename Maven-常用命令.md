1. **安装POM**
* mvn install:install-file -DgroupId=com.hzinfo -DartifactId=framework-core -Dversion=2.3.4 -Dpackaging=pom -Dfile=framework-core-2.3.4.pom
2. **安装jar,指定pom文件**
* 查阅install:install-file命令官方说明

    http://maven.apache.org/plugins/maven-install-plugin/install-file-mojo.html

* mvn install:install-file -DgroupId=com.hzinfo.plugin -DartifactId=packageincrement -Dversion=1.2.3 -Dpackaging=jar -Dfile=packageincrement-1.2.3.jar -DpomFile=packageincrement-1.2.3.pom
