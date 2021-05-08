## Windows+Idea Spark源码阅读环境搭建
### 1 环境准备
+ 安装maven(3.5.4), 配置源为阿里源
+ 安装jdk(1.8)
+ 安装scala(2.12.13)
+ 安装git

**以上均需把安装目录里的bin目录配置在环境变量Path里**

### 2 编译Spark源码
+ GitHub上下载Spark源码(3.1)并解压
+ 修改pom.xml文件：修改maven.version和scala.version为安装的版本
+ cmd里去到解压目录，编译：mvn -T 4 -DskipTests clean package

**编译过程可能出现的问题：**
+ 抛IOException，例如找不到javac或者bash，请确认安装对应软件并设置环境变量
+ 下载相关依赖出错，可能对应依赖版本不存在导致，可以更改依赖版本(注意版本不要差太大)或手工下载到对应版本到依赖存放路径

### 3 导入工程到IDEA
+ File -> Open -> 选择pom.xml -> Open as Project
+ File -> Setting -> 直接搜索maven -> 更改Maven home directory(默认为IDEA的maven，配置为手动安装的)

### 4 运行example
**examples -> src -> scala -> LogQuery -> 右键 Run，即可成功看到成功运行spark程序(需做以下配置)**
+ Run -> Edit Configurations -> 点左上的 + -> Application, 在VM options: 里面，加上-Dspark.master=local，让spark可直接在本机启动
+ 并勾选Include dependencies with "Provided" scope

### 5 总结
**编译 -> 导入 -> 运行**