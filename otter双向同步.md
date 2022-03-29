## otter

https://github.com/alibaba/otter/wiki/Introduction

otter是alibaba开源的一个数据同步工具，也是canal的父项目，它使用canal来读取数据源的增量数据，通过在事务头和尾中插入标识的方式，解决了双向同步的数据回环问题。

## 部署

搭配otter使用时，otter和canal-for-ob均需要使用最新代码。

### 准备

- ob集群：两个集群一个作为主集群，一个作为从集群。DML可以双向同步，DDL只支持从主集群向从集群同步。
- [oblogproxy](https://github.com/oceanbase/oblogproxy)：确保oblogproxy和ob集群之间的网络通畅，可以使用 [logproxy-client](https://github.com/oceanbase/oblogclient/blob/master/logproxy-client/src/test/java/com/oceanbase/clogproxy/client/LogProxyClientTest.java) 进行验证。
- 元信息数据库：可以使用单独的db，也可以使用ob集群中的一个。
- jdk 8
- maven

### 安装otter压缩包

获取最新的canal安装包

```shell
git clone https://github.com/oceanbase/canal.git
cd canal
./mvnw clean package -DskipTests=true -Prelease
```

生成的压缩包在target目录下，将其中的 deployer 解压到部署目录，此处以 `/usr/local/otter` 为例

```shell
mkdir -p /usr/local/otter/canal
tar -zxvf targer/canal.deployer-1.1.6-SNAPSHOT.tar.gz -C /usr/local/otter/canal
```

获取最新的otter安装包

```shell
git clone https://github.com/alibaba/otter.git
cd otter
mvn clean package -DskipTests=true -Prelease
```

生成的压缩包在target目录下，将manager和node分别解压到部署目录

```shell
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

### 初始化otter数据表

在 manager 元数据库中执行 [otter-manager-schema.sql](https://raw.github.com/alibaba/otter/master/manager/deployer/src/main/resources/sql/otter-manager-schema.sql)，在双向同步的ob集群分别执行 [otter-system-ddl-mysql.sql](https://raw.githubusercontent.com/alibaba/otter/master/node/deployer/src/main/resources/sql/otter-system-ddl-mysql.sql)。

在ob执行授权语句时会出现报错，如果只有 REPLICATION 和 EXECUTE 相关的报错则可以忽略不计，这里我们并不需要这些权限。

### 配置并启动

配置文件的修改可以参考：
- https://github.com/alibaba/otter/wiki/Manager_Quickstart
- https://github.com/alibaba/otter/wiki/Node_Quickstart

## 创建双向同步channel



