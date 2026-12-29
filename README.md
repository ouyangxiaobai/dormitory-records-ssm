# 学生宿舍管理系统

[99源码网 · 项目介绍](https://ym.maptoface.com/archives/51448) · [GitHub](https://github.com/ouyangxiaobai/dormitory-records-ssm) · [Gitee](https://gitee.com/asdfasdasdfe/dormitory-records-ssm)

宿管业务以楼栋、房间、班级和学生为基础。系统还提供晚归登记，相关数据独立存放于 s_wangui 表。

## 原项目运行截图

以下界面来自项目的运行记录，初始化空库后需另行准备本地测试数据。

### 系统登录

![系统登录](docs/1.png)

### 宿舍信息列表

![宿舍信息列表](docs/2.png)

### 后台记录查询

![后台记录查询](docs/3.png)

### 信息维护表单

![信息维护表单](docs/4.png)

## 初始化数据库

[SQL 脚本](schema.sql) 包含 6 张表的结构。请从仓库根目录启动 MySQL 客户端，使用独立的空库。

~~~sql
CREATE DATABASE dormitory_ssm CHARACTER SET utf8mb4;
USE dormitory_ssm;
SOURCE schema.sql;
~~~

## 部署应用

按动态 Web 工程导入，设置 src 为源码目录、WebContent 为站点根目录。在 [db.properties](src/db.properties) 设置 jdbc.url、jdbc.username、jdbc.password。使用站点根路径进入，WEB-INF/jsp 下的登录视图由应用转发。

建议使用隔离的 JDK 8、Tomcat 8.5 和 MySQL 5.7 环境。按文末清单补齐有权使用的依赖，将业务依赖放入 WEB-INF/lib。Servlet 和 JSP API 由容器提供。

若 Tomcat 使用 8080 端口，部署上下文设为 `/DormManager`，访问 `http://localhost:8080/DormManager/`。
请勿将本机数据库口令提交到仓库。

## 功能检查

先在 s_user 中配置本地管理账号，建立楼栋和宿舍，再准备班级与虚构学生。录入晚归记录后回查学生与宿舍的关联，勿使用真实学生个人资料。

## 原工程依赖清单

下列文件名从原工程提取，仅用于定位依赖，不包含二进制文件。旧工程可能同时保留同一组件的多个版本，部署前请核对兼容性。

~~~text
ant-1.9.6.jar
ant-launcher-1.9.6.jar
aopalliance-1.0.jar
asm-5.1.jar
aspectjweaver-1.8.4.jar
cglib-3.2.4.jar
commons-dbcp2-2.1.1.jar
commons-fileupload-1.3.3.jar
commons-io-2.6.jar
commons-lang3-3.4.jar
commons-logging-1.2.jar
commons-pool2-2.4.2.jar
jackson-annotations-2.8.6.jar
jackson-core-2.8.6.jar
jackson-databind-2.8.6.jar
javassist-3.21.0-GA.jar
javax.annotation.jar
javax.ejb.jar
javax.jms.jar
javax.persistence.jar
javax.resource.jar
javax.servlet.jar
javax.servlet.jsp.jar
javax.transaction.jar
log4j-1.2.17.jar
log4j-api-2.3.jar
log4j-core-2.3.jar
mybatis-3.4.2.jar
mybatis-spring-1.3.1.jar
mysql-connector-java-5.1.40-bin.jar
ognl-3.1.12.jar
slf4j-api-1.7.22.jar
slf4j-log4j12-1.7.22.jar
spring-aop-4.3.6.RELEASE.jar
spring-aspects-4.3.6.RELEASE.jar
spring-beans-4.3.6.RELEASE.jar
spring-context-4.3.6.RELEASE.jar
spring-core-4.3.6.RELEASE.jar
spring-expression-4.3.6.RELEASE.jar
spring-jdbc-4.3.6.RELEASE.jar
spring-tx-4.3.6.RELEASE.jar
spring-web-4.3.6.RELEASE.jar
spring-webmvc-4.3.6.RELEASE.jar
taglibs-standard-impl-1.2.5.jar
taglibs-standard-spec-1.2.5.jar
~~~

## 许可与验证范围

自有代码采用 [MIT](LICENSE) 许可，第三方声明与许可保留。安装步骤根据源码和原目录整理，未完成部署测试。旧版框架仅建议在隔离的本地环境中使用。
