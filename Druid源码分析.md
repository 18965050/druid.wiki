# 序言
Druid是阿里开源的一个JDBC数据源连接池, 其最大的特性就是"为监控而生". 不仅可以监控数据库的各种操作性能, 还提供了对WebApp, WebUrl, SpringBean等的监控. 

按照Druid创始者温少的说法, Druid的优势在于:
- 强大的监控特性
- 扩展方便. 对其核心Filter的扩展即支持配置文件的配置扩展, 也支持JDK6中ServiceLoader SPI方式的扩展
- 集合了开源和商业数据库连接池的优秀特性，并结合阿里巴巴大规模苛刻生产环境的使用经验进行优化。 
- 持续改进. 社区活跃度及参与度高. 

目前Druid已应用配置在我们的项目中, 对于我们进行网站的性能分析和问题定位都提供了极大的帮助. 

# 整体分析
Druid的核心是DruidDataSource, 其提供数据源连接池和监控统计等的功能(后者通过StatFilter来实现). Druid维护一个过滤器集合, 通过过滤器链(FilterChain)来组织各个过滤器的过滤操作. 

另外, 考虑到分布式部署情况下的操作(比如统计数据获取等), Druid使用JMX作为远程操作技术.

DruidDataSource在Spring的配置如下:
```
<!--非完整配置. 可参考 https://github.com/alibaba/druid/wiki/%E9%85%8D%E7%BD%AE_DruidDataSource%E5%8F%82%E8%80%83%E9%85%8D%E7%BD%AE -->
<bean id="dataSource" class="com.alibaba.druid.pool.DruidDataSource"
	init-method="init" destroy-method="close">
	<property name="driverClassName" value="${jdbc.driver}" />
	<property name="url" value="${jdbc.url}" />
	<property name="username" value="${jdbc.username}" />
	<property name="password" value="${jdbc.password}" />
	<property name="defaultAutoCommit" value="false" />
	<!-- 开发环境中配置. 正式环境如考虑性能影响,可去除某些Filter -->
	<property name="filters" value="stat,slf4j" />
	<!-- 多长时间后,将监控信息输出到日志 -->
	<property name="timeBetweenLogStatsMillis" value="300000" /> 
	<!-- 初始连接池的大小. 当配置>0时, 会在初始化时就生成Sql连接. 否则, 直到有连接请求来才生成Sql连接 -->
	<property name="initialSize" value="3" />
</bean>
```

## 启动流程
![DruidDataSource初始化](attachment/img/druiddatasource-init.png)

DruidDataSource的初始化很简单, 其流程为:
- 加载配置的Filters
- 当进行Sql对象操作时(DataSource, Connection, Statment, Callable, ResultSet),以责任链模式进行拦截,并对Filter进行操作调用
- 当配置initialSize>0时, 初始化Sql Connection
- 创建LogStat线程, CreateConnection线程和Connection销毁定时任务并启动
- 注册MBean,便于监管和远程调用.

## 过滤器
Filter是Druid中的核心接口. 提供了Druid不同于其他数据源连接池的扩展功能. Druid中默认提供的Filter配置在 /META-INF/druid-filter.properties文件中. 

```
druid.filters.default=com.alibaba.druid.filter.stat.StatFilter
druid.filters.stat=com.alibaba.druid.filter.stat.StatFilter
druid.filters.mergeStat=com.alibaba.druid.filter.stat.MergeStatFilter
druid.filters.counter=com.alibaba.druid.filter.stat.StatFilter
druid.filters.encoding=com.alibaba.druid.filter.encoding.EncodingConvertFilter
druid.filters.log4j=com.alibaba.druid.filter.logging.Log4jFilter
druid.filters.slf4j=com.alibaba.druid.filter.logging.Slf4jLogFilter
druid.filters.commonlogging=com.alibaba.druid.filter.logging.CommonsLogFilter
druid.filters.commonLogging=com.alibaba.druid.filter.logging.CommonsLogFilter
druid.filters.wall=com.alibaba.druid.wall.WallFilter
druid.filters.config=com.alibaba.druid.filter.config.ConfigFilter
```

Filter接口类图为:

![Filter类图](attachment/img/filter-class-hierarchy.png)


### 过滤器配置
Druid中提供的过滤器配置有三种方式: 
- 通过别名配置, 即对DruidDataSource的filters属性配置别名. 多个别名通过逗号分隔
- 通过proxyFilters配置. 这种方式适用于对内置filter的默认配置值需要修改的情况下. 注意proxyFilters和filter之间不是覆盖的关系, 而是组合的关系. 详见: [通过proxyFilters属性配置](https://github.com/alibaba/druid/wiki/%E9%85%8D%E7%BD%AE_StatFilter#3-%E9%80%9A%E8%BF%87proxyfilters%E5%B1%9E%E6%80%A7%E9%85%8D%E7%BD%AE "通过proxyFilters属性配置")
- 通过ServiceLoader SPI方式自定义Filter,并添加@AutoLoad(value=true)注解, 这样自定义的Filter在DruidDataSource初始化时会加载. 

### 默认Filter说明

#### StatFilter
StatFilter提供了对各种Sql操作的统计. 统计的Sql对象包括: CallableStatment, PreparedStatement, ResultSet, ResultSetMetaData, Clob, Connection, DataSource, Statement, Wrap等等. 

详见 [配置_StatFilter](https://github.com/alibaba/druid/wiki/%E9%85%8D%E7%BD%AE_StatFilter "配置_StatFilter")

#### MergeStatFilter
MergeStatFilter用于Sql在没有参数化(PreparedStatement)情况下的合并. 配置方式有三种. 

详见: [使用MergeStatFilter](https://github.com/alibaba/druid/wiki/%E9%85%8D%E7%BD%AE_StatFilter#4-sql%E5%90%88%E5%B9%B6%E9%85%8D%E7%BD%AE "使用MergeStatFilter")

#### ConfigFilter
ConfigFilter主要用于三个方面:
- 从配置文件中读取配置
- 从远程http文件中读取配置. 这个特别适用于集群中一个配置适配到多个应用的Druid配置中
- 为数据库密码提供加密功能

详见 [使用ConfigFilter](https://github.com/alibaba/druid/wiki/%E4%BD%BF%E7%94%A8ConfigFilter "使用ConfigFilter")

#### EncodingConvertFilter
EncodingConvertFilter用于数据库和应用之间数据的编码转换.

详见 [使用EncodingConvertFilter](https://github.com/alibaba/druid/wiki/%E4%BD%BF%E7%94%A8EncodingConvertFilter "使用EncodingConvertFilter")

#### WallFilter
WallFilter是个功能十分强大的Filter, 其基于Sql语义分析,可以对数据库的各种对象(Table, Schema, Function, Variant等)进行访问控制, 有效预防SQL攻击. 

详见:
[简介_WallFilter](https://github.com/alibaba/druid/wiki/%E7%AE%80%E4%BB%8B_WallFilter "简介_WallFilter")
[配置 wallfilter](https://github.com/alibaba/druid/wiki/%E9%85%8D%E7%BD%AE-wallfilter "配置 wallfilter")

#### Log4jLogFilter, Slf4jLogFilter, CommonsLogFilter
这三个Filter公共继承自LogFilter, 提供了日志统计,记录的功能. 

详见 [配置_LogFilter](https://github.com/alibaba/druid/wiki/%E9%85%8D%E7%BD%AE_LogFilter "配置_LogFilter")

## 监控展示
统计数据有了, 但如何进行直观的展示呢? Druid通过Web页面进行监控管理. 除了Sql统计以外, Druid还提供了url,spring关联的监控展示. 

统计数据以RESTful URL的形式请求,JSON的格式组织,便于满足不同client的请求操作. 涉及到的主要类有:
- DruidStatService: 数据统计服务器. 可以以Local或JMX的方式获取统计数据
- DruidStatManagerFacade.returnJSONBasicStat()方法: 首页的统计信息. 对应 **<font color="blue"> /druid/index.html </font>** 统计页面
- JdbcDataSourceStat: DataSource统计, 对应 **<font color="blue">/druid/datasource.html</font>** 统计页面
- JdbcSqlStat: Sql统计. 对应 **<font color="blue">/druid/sql.html</font>** 统计页面
- WallProvider及其子类,WallSqlStat: Sql防火墙统计. 对应 **<font color="blue">/druid/wall.html</font>** 统计页面
- WebAppStat: Web应用统计. 对应 **<font color="blue">/druid/webapp.html</font>** 统计页面
- WebURIStat: Web连接统计. 对应 **<font color="blue">/druid/weburi.html</font>** 统计页面
- WebSessionStat: Web会话统计. 对应 **<font color="blue">/druid/websession.html</font>** 统计页面
- SpringStat: Spring关联统计. 对应 **<font color="blue">/druid/spring.html</font>** 统计页面

**<font color="red">注意: 上述统计类有些是支持JMX的(实现XXXMBean接口),比如JdbcDataSourceStat,JdbcSqlStat;有些不支持JMX,比如WallSqlStat,WebAppStat等. 这是由于这些统计类不需要远程操作.</font>**

### 配置
- web.xml中配置StatViewServlet. 详见 [配置_StatViewServlet配置](https://github.com/alibaba/druid/wiki/%E9%85%8D%E7%BD%AE_StatViewServlet%E9%85%8D%E7%BD%AE "配置_StatViewServlet配置")
- 如果需要Web统计信息, 需要配置WebStatFilter. 详见 [配置_配置WebStatFilter](https://github.com/alibaba/druid/wiki/%E9%85%8D%E7%BD%AE_%E9%85%8D%E7%BD%AEWebStatFilter "配置_配置WebStatFilter")
- 如果需要Spring关联的统计信息. 需要已AOP的方式对Bean进行拦截. Druid中提供了两种拦截方式: 按方法名正则拦截和按类型拦截. 详见 [配置_Druid和Spring关联监控配置](https://github.com/alibaba/druid/wiki/%E9%85%8D%E7%BD%AE_Druid%E5%92%8CSpring%E5%85%B3%E8%81%94%E7%9B%91%E6%8E%A7%E9%85%8D%E7%BD%AE "配置_Druid和Spring关联监控配置")


## JMX
在互联网应用部署中,为了应用的扩展, 往往进行应用分层, 分布式部署和服务化调用. 比如数据库访问的DAO层部署在第一个应用中, 而页面, WebMVC部署在第二个应用中.第二个应用不需要配置DruidDataSource, 但又如何能获取到数据库操作的统计信息并展示在统计页面中呢

Druid开发人员已经考虑到了上述的情况, 并使用JMX MBean的方式来实现数据的远程获取. 具体针对上述情况, 要实现Druid统计统计展示, 配置步骤如下:
- MBean Server注册MBean. 这一步不需要我们配置, Druid代码中相应的类都注册为MBean了
- 应用一启用JMX连接管理.JDK默认采用的是rmi连接适配协议.有两种启用方式:
	- 通过VM配置参数:
	
	```
	-Dcom.sun.management.jmxremote = true
	-Dcom.sun.management.jmxremote.port = xxxx 
	-Dcom.sun.management.jmxremote.authenticate = false|true 
	-Dcom.sun.management.jmxremote.ssl = false|true
	-Dcom.sun.management.jmxremote.password.file = pathTo/my.password #认证配置
	-Dcom.sun.management.jmxremote.access.file = pathTo/my.access #授权配置
	```

	- 编码通过JMXConnectorServer:
	
	```
	LocateRegistry.createRegistry(9009);
	MBeanServer mbs = ManagementFactory.getPlatformMBeanServer();
	Map<String, Object> env = new HashMap<String, Object>();
	env.put("com.sun.management.jmxremote", "true");
	env.put("com.sun.management.jmxremote.port", "9009");
	env.put("com.sun.management.jmxremote.local.only", "false");
	env.put("com.sun.management.jmxremote.authenticate", "false");
	env.put("com.sun.management.jmxremote.ssl", "false");

	JMXServiceURL url = new JMXServiceURL("service:jmx:rmi:///jndi/rmi://localhost:9009/jmxrmi");
	JMXConnectorServer cs = JMXConnectorServerFactory.newJMXConnectorServer(url, env, mbs);
	cs.start();	
	```

- 应用二中StatViewServlet配置初始化参数jxmUrl.配置如下:

	```
    <servlet>
        <servlet-name>DruidStatView</servlet-name>
        <servlet-class>com.alibaba.druid.support.http.StatViewServlet</servlet-class>
 		<!-- Druid JMX方式获取统计信息. 由于DataSource不在这个应用中配置 --> 
        <init-param>  
            <param-name>jmxUrl</param-name>  
            <param-value>service:jmx:rmi:///jndi/rmi://localhost:9009/jmxrmi</param-value>  
        </init-param>
        <load-on-startup>2</load-on-startup>
    </servlet>
    <servlet-mapping>
        <servlet-name>DruidStatView</servlet-name>
        <url-pattern>/druid/*</url-pattern>
    </servlet-mapping> 
	```
- 上述配置会使所有页面的统计信息均从JMX获取. 但譬如WebApp, WebUri,Spring等统计信息应该从本地获取, 因此需要扩展StatViewServlet.一个简单的扩展类如下:

	```
	@SuppressWarnings("serial")
	public class EnvironmentStatViewServlet extends StatViewServlet {
	
		private static final Pattern JMXURL_PATTERN = Pattern.compile("^/webapp|^/weburi|^/websession|^/spring");
	
		@Override
		protected String process(String url) {
			if (JMXURL_PATTERN.matcher(url).find()) {
				return DruidStatService.getInstance().service(url);
			} else {
				return super.process(url);
			}
	
		}
	
	}
	```
	
	并修改web.xml中对于StatViewServlet的配置. 修改为:

	```
    <servlet>
        <servlet-name>DruidStatView</servlet-name>
        <servlet-class>cn.xyz.puck.druid.EnvironmentStatViewServlet</servlet-class>
 		<!-- Druid JMX方式获取统计信息. 由于DataSource不在这个应用中配置 --> 
        <init-param>  
            <param-name>jmxUrl</param-name>  
            <param-value>service:jmx:rmi:///jndi/rmi://localhost:9009/jmxrmi</param-value>  
        </init-param>
        <load-on-startup>2</load-on-startup>
    </servlet>
    <servlet-mapping>
        <servlet-name>DruidStatView</servlet-name>
        <url-pattern>/druid/*</url-pattern>
    </servlet-mapping> 
	```
 