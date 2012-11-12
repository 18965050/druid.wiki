Welcome everyone to use Druid, FAQ answers here, we want to help.

# 1. What is Druid?
Druid is the best in the java language database connection pool. Druid to provide a powerful monitoring and extended functionality.

# 2. Where to download?
* released version download：<br/>
github downloads : https://github.com/AlibabaTech/druid/downloads <br/>
maven central repository: http://central.maven.org/maven2/com/alibaba/druid/ <br/>
Alibaba open source repository: http://code.alibabatech.com/mvn/releases/com/alibaba/druid/ <br/>

* snapshots versions<br/>
http://code.alibabatech.com/mvn/snapshots/com/alibaba/druid/

# 3. how to get the source code
Driud is an open source project, hosting on github, source code repository: https://github.com/AlibabaTech/druid

# 4. maven config
since 0.1.18, druid deploy to maven central repository, so you only need to add the dependency to the pom.xml, such as:

		<dependency>
			<groupId>com.alibaba</groupId>
			<artifactId>druid</artifactId>
			<version>${druid-version}</version>
		</dependency>

# 5. 怎么打开Druid的监控统计功能
Druid的监控统计功能是通过filter-chain扩展实现，如果你要打开监控统计功能，配置StatFilter，具体看这里：https://github.com/AlibabaTech/druid/wiki/%E9%85%8D%E7%BD%AE_StatFilter

# 6. 怎样使用Druid的内置监控页面
内置监控页面是一个Servlet，具体配置看这里：https://github.com/AlibabaTech/druid/wiki/%E9%85%8D%E7%BD%AE_StatViewServlet%E9%85%8D%E7%BD%AE

# 7. 内置监控中的Web和Spring关联监控怎么配置？
* Web关联监控配置 <br/>
https://github.com/AlibabaTech/druid/wiki/%E9%85%8D%E7%BD%AE_%E9%85%8D%E7%BD%AEWebStatFilter
* Spring关联监控配置 <br/>
https://github.com/AlibabaTech/druid/wiki/%E9%85%8D%E7%BD%AE_Druid%E5%92%8CSpring%E5%85%B3%E8%81%94%E7%9B%91%E6%8E%A7%E9%85%8D%E7%BD%AE

# 8. 怎么配置防御SQL注入攻击
Druid提供了WallFilter，它是基于SQL语义分析来实现防御SQL注入攻击的。具体配置看这里：http://code.alibabatech.com/wiki/display/Druid/WallFilterConfig

# 9. Druid有没有参考配置
不同的业务场景需求不同，你可以使用我们的参考配置，但建议你仔细阅读相关文档，了解清楚之后做定制配置。
https://github.com/AlibabaTech/druid/wiki/%E9%85%8D%E7%BD%AE_DruidDataSource%E5%8F%82%E8%80%83%E9%85%8D%E7%BD%AE

# 10. 我想日志记录JDBC执行的SQL，如何配置
Druid提供了Log4jFilter、CommonsLogFilter和Slf4jFilter，具体配置看这里 https://github.com/AlibabaTech/druid/wiki/%E9%85%8D%E7%BD%AE_LogFilter

# 11. 我的程序可能产生连接泄漏了，有什么办法？
Druid提供了多种监测连接泄漏的手段，具体看这里：https://github.com/AlibabaTech/druid/wiki/%E8%BF%9E%E6%8E%A5%E6%B3%84%E6%BC%8F%E7%9B%91%E6%B5%8B

# 12. 在Druid中使用PSCache会有内存占用过大问题么？
连接Oracle数据库，打开PSCache，在其他的数据库连接池都会存在内存占用过多的问题，Druid是唯一解决这个问题的连接池。具体看这里：http://code.alibabatech.com/wiki/pages/viewpage.action?pageId=6951277

# 13. 有没有和其他数据库连接池的对比？
* 各种数据库连接池对比 http://code.alibabatech.com/wiki/pages/viewpage.action?pageId=6951797

# 14. 从其他连接池迁移要注意什么？
* 不同连接池的参数参照对比：
http://code.alibabatech.com/wiki/pages/viewpage.action?pageId=6947005
* DBCP迁移 http://code.alibabatech.com/wiki/pages/viewpage.action?pageId=6950500

# 15. Druid中有没有类似Jboss DataSource中的ExceptionSorter
ExceptionSorter是JBoss DataSource中的优秀特性，Druid也有一样功能的ExceptionSorter，但不用手动配置，自动识别生效的。具体看这里：http://code.alibabatech.com/wiki/display/Druid/ExceptionSorter

# 16. Druid中的maxIdle为什么是没用的？
maxIdle是Druid为了方便DBCP用户迁移而增加的，maxIdle是一个混乱的概念。连接池只应该有maxPoolSize和minPoolSize，druid只保留了maxActive和minIdle，分别相当于maxPoolSize和minPoolSize。

# 17. 我的应用配置的是JNDI数据源，可以用DruidDataSource么？
DruidDataSource支持JNDI配置，具体看这里：http://code.alibabatech.com/wiki/pages/viewpage.action?pageId=2916633 <br/>
具体实现的类是这个：com.alibaba.druid.pool.DruidDataSourceFactory，你可以阅读代码加深理解。

# 18. 我的应用已使用DBCP，是代码中写死的，怎样更换为Druid？
可以的，Druid提供了一个中完全平滑迁移DBCP的办法。
* 1) 从https://github.com/AlibabaTech/druid-wrapper/downloads 下载druid-wrapper-0.0.1-SNAPSHOT.jar <br/>
* 2) 加入druid-xxx.jar <br/>
* 3) 从你的WEB-INF/lib/中删除dbcp-xxx.jar <br/>
* 4) 按需要加上配置，比如JVM启动参数加上-Ddruid.filters=stat，动态配置druid的filters <br/>

这种用法，使得可以在一些非自己开发的应用中使用Druid，例如在sonar中部署druid，sonar是一个使用jruby开发的web应用，写死了DBCP，只能够通过这种方法来更换。

# 19. 我想试用快照版本，怎么获取？
直接获取快照版本的地址是：http://code.alibabatech.com/mvn/snapshots/com/alibaba/druid/ ，使用快照版本建议加入我们QQ群 92748305，遇到问题直接反馈给我们。

# 20. 有一些SQL执行很慢，我希望日志记录下来，怎么设置？
在StatFilter配置中有慢SQL执行日志记录，看这里 https://github.com/AlibabaTech/druid/wiki/%E9%85%8D%E7%BD%AE_StatFilter

# 21. 我希望加密我的数据库密码怎么吧
运维和DBA都不希望把密码明文直接写在配置文件中，Druid提供了数据库秘密加密的功能。具体看这里：https://github.com/AlibabaTech/druid/wiki/%E4%BD%BF%E7%94%A8ConfigFilter

# 22. 如何参与Druid的开发
Druid是一个通过github开源的项目，github的特性，使得你很容易参与其中。这里有详细说明 https://github.com/AlibabaTech/druid/wiki/%E5%A6%82%E4%BD%95%E5%8F%82%E4%B8%8E
