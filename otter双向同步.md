## otter

https://github.com/alibaba/otter/wiki/Introduction

otter是alibaba开源的一个数据同步工具，也是canal的父项目，它使用canal来读取数据源的增量数据，通过在事务头和尾中插入标识的方式，解决了双向同步的数据回环问题。

## 部署

搭配otter使用时，otter和canal-for-ob均需要使用最新代码。

### 0 准备

必备组件：
- ob集群：两个集群一个作为主集群，一个作为从集群。DML可以双向同步，DDL只支持从主集群向从集群同步。
- [oblogproxy](https://github.com/oceanbase/oblogproxy)：确保oblogproxy和ob集群之间的网络通畅，可以使用 [logproxy-client](https://github.com/oceanbase/oblogclient/blob/master/logproxy-client/src/test/java/com/oceanbase/clogproxy/client/LogProxyClientTest.java) 进行验证。
- 元信息数据库：可以使用单独的db，也可以使用ob集群中的一个。
- Zookeeper：otter manager 和 otter node 运行依赖
- JDK 8：otter manager 和 otter node 运行环境

若从源码进行编译，还需要 Git 和 Maven

### 1 安装otter压缩包

#### 使用已发布的安装包

- [manager.deployer-4.2.19-SNAPSHOT.tar.gz](https://github.com/oceanbase/canal/releases/download/canal-for-ob-rc3-bp1/manager.deployer-4.2.19-SNAPSHOT.tar.gz)
- [node.deployer-4.2.19-SNAPSHOT.tar.gz](https://github.com/oceanbase/canal/releases/download/canal-for-ob-rc3-bp1/node.deployer-4.2.19-SNAPSHOT.tar.gz)

#### 源码构建

首先获取最新代码
```shell
git clone https://github.com/oceanbase/canal.git
git clone https://github.com/alibaba/otter.git
```

安装otter的本地依赖

```shell
cd otter
bash install.sh
```

从源码构建otter有两种方式：

a. 先本地安装canal，之后修改otter的pom文件进行构建

b. 分别构建otter和canal，然后替换otter中的canal依赖

##### a. 本地安装canal后构建otter

本地安装canal

```shell
cd canal
./mvnw clean install -DskipTests=true
```

修改otter的pom文件，将其中的`otter_canal_version`改成`1.1.6-SNAPSHOT`。之后打包otter并解压到指定目录，以 `/usr/local/otter` 为例

```
cd otter
vim pom.xml
mvn clean package -DskipTests=true -Prelease

mkdir -p /usr/local/otter/manager
mkdir -p /usr/local/otter/node
tar -zxvf targer/manager.deployer-4.2.19-SNAPSHOT.tar.gz -C /usr/local/otter/manager
tar -zxvf targer/node.deployer-4.2.19-SNAPSHOT.tar.gz -C /usr/local/otter/node
```

##### b. 分别构建后替换otter依赖

构建并解压otter和canal到指定目录，以 `/usr/local/otter` 为例

```shell
cd canal
./mvnw clean package -DskipTests=true -Prelease
mkdir -p /usr/local/otter/canal
tar -zxvf targer/canal.deployer-1.1.6-SNAPSHOT.tar.gz -C /usr/local/otter/canal

cd ../otter
mvn clean package -DskipTests=true -Prelease
mkdir -p /usr/local/otter/manager
mkdir -p /usr/local/otter/node
tar -zxvf targer/manager.deployer-4.2.19-SNAPSHOT.tar.gz -C /usr/local/otter/manager
tar -zxvf targer/node.deployer-4.2.19-SNAPSHOT.tar.gz -C /usr/local/otter/node
```

替换 manager 和 node 目录下的依赖为最新的canal

```shell
cd /usr/local/otter

rm -rf manager/lib/canal.*
cp canal/lib/canal.* manager/lib/

rm -rf node/lib/canal.*
cp canal/lib/canal.* node/lib/
cp canal/lib/common-1.0.3.jar node/lib/
cp canal/lib/logproxy-client-1.0.3.jar node/lib/ 
cp canal/lib/lz4-java-1.8.0.jar node/lib/
rm -f manager/lib/canal.prometheus*.jar
```

### 2 初始化otter数据表

在 manager 元数据库中执行 [otter-manager-schema.sql](https://raw.github.com/alibaba/otter/master/manager/deployer/src/main/resources/sql/otter-manager-schema.sql)，在双向同步的ob集群分别执行 [otter-system-ddl-mysql.sql](https://raw.githubusercontent.com/alibaba/otter/master/node/deployer/src/main/resources/sql/otter-system-ddl-mysql.sql)。

在ob执行授权语句时会出现报错，如果只有 REPLICATION 和 EXECUTE 相关的报错则可以忽略不计，这里我们并不需要这些权限。

### 3 配置 manager

参考 https://github.com/alibaba/otter/wiki/Manager_Quickstart

### 4 配置 node

参考 https://github.com/alibaba/otter/wiki/Node_Quickstart

### 5 创建双向同步channel

#### 5.1 配置管理：数据源配置

添加 MYSQL 类型数据源，添加ob集群的连接串作为URL，两个集群对应两个数据源。

#### 5.2 配置管理：数据表配置

分别为两个数据源创建需要同步的表格，此处的schema name不包含租户名，支持正则匹配。

#### 5.3 配置管理：canal配置

为两个数据源添加canal，类型选择oceanbase。需要注意的是，因为canal实际上是直接跟oblogproxy相连接的，此处的数据库地址需要填写的是oblogproxy的ip和端口。其他参数可以参考 [部署canal.deployer（OB作为数据源）](https://github.com/oceanbase/canal/wiki/%E9%83%A8%E7%BD%B2canal.deployer%EF%BC%88OB%E4%BD%9C%E4%B8%BA%E6%95%B0%E6%8D%AE%E6%BA%90%EF%BC%89)。

#### 5.4 同步管理：Channel管理

首先创建一个channel，之后进入channel，创建两个方向的pipeline。

在创建pipeline时，需要选定一个同步方向为`主站点`，高级设置中可以调整日志和异常处理等配置，其中 `支持ddl同步` 选项只能在 `主站点` 开启。

pipeline配置完成后，分别为两个pipeline添加映射关系，完成后即可启用该channel。

## 问题排查

### 平台日志

当pipeline处理出错时，可以在pipeline页面点击“日志”进入日志界面查看异常信息。

### 本地日志

与canal类似，otter的manager和node模块也都是deployer加底层组件的两层结构，其日志也主要有两种。
- manager：manager deployer的日志在 logs/manager.log 中，组件日志在logs目录下的其他文件中。
- node：node deployer的日志在 logs/node/node.log，具体的node实例的日志在 logs/${nid}/ 目录下。