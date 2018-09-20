服务端开发语言： Java

客户端（Agent）：Python

运行环境：jdk1.8及以上、Tomcat7.0及以上

客户端适配：因为是在centos 环境开发，只能确定支持centos6.5及以上版本，暂不清楚是否支持其它的系统

安装使用：

1. 下载mysql SQL , 新建数据库执行 SQL

2. 下载 服务端WAR 包，按照普通的 JAVA WEB 项目部署即可，启动前修改   WEB-INF/class/jdbc.properties , 修改成自己的数据库服务器的相关信息

3. 启动 TOMCAT 访问    http://ip:port
<img src="https://github.com/autohawkeye/autoHawkeye/blob/master/image/QQ%E6%88%AA%E5%9B%BE20180920101058.png?raw=true"/>

4. 初始登录账号  admin/admin

5. 邮箱设置， QQ邮箱，163邮箱都需要开通 pop3功能，这个在各自的邮箱设置里可以找到。
<img src="https://github.com/autohawkeye/autoHawkeye/blob/master/image/QQ%E6%88%AA%E5%9B%BE20180920101622.png?raw=true"/>
以上功能还有待完善及改进，希望大家多提出意见或建议，技术交流QQ群：818087362
