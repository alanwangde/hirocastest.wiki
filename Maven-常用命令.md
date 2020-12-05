1. **安装POM**
* mvn install:install-file -DgroupId=com.icinfo -DartifactId=framework-support -Dversion=2.1.8 -Dpackaging=pom -Dfile=framework-support-2.1.8.pom
2. **安装jar,指定pom文件**
* 查阅install:install-file命令官方说明

    http://maven.apache.org/plugins/maven-install-plugin/install-file-mojo.html

* mvn install:install-file -DgroupId=com.icinfo.plugin -DartifactId=hxpackincrement -Dversion=1.0.beta.2 -Dpackaging=jar  -Dfile=hxpackincrement-1.0.beta.2.jar -DpomFile=hxpackincrement-1.0.beta.2.pom
