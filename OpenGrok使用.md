OpenGrok主要作为搜索Android代码
1.安装Tomcat
下载http://tomcat.apache.org/
解压,并进入bin/目录,启动Tomcat服务
./startup.sh
验证是否启动成功:http://localhost:8080

2.配置OpenGrok
git clone https://github.com/OpenGrok/OpenGrok.git
进入仓库根目录执行:
ant
然后复制source.war,到Tomcat目录webapps

浏览器执行进入http://localhost:8080/source 看到Opengrok界面证明运行成功.

修改Tomcat/webapps/source/WEB-INF/web.xml配置文件
<context-param>
    <param-name>CONFIGURATION</param-name>
    <param-value>/home/hanzhen/mnt/opengrok/etc/configuration.xml</param-value>
    <description>Full path to the configuration file where OpenGrok can read it'
s configuration</description>
  </context-param>

建立源码索引:注意区分data directory and source root
OPENGROK_VERBOSE=true OPENGROK_INSTANCE_BASE=/tank/opengrok \
       ./OpenGrok index /tank/source

待续......