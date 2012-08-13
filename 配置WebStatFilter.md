WebStatFilter用于采集web-jdbc关联监控的数据。

# web.xml配置

      <filter>
      	<filter-name>DruidWebStatFilter</filter-name>
      	<filter-class>com.alibaba.druid.support.http.WebStatFilter</filter-class>
      	<init-param>
      		<param-name>exclusions</param-name>
      		<param-value>*.js,*.gif,*.jpg,*.png,*.css,*.ico,/druid/*</param-value>
      	</init-param>
      </filter>
      <filter-mapping>
      	<filter-name>DruidWebStatFilter</filter-name>
      	<url-pattern>/*</url-pattern>
      </filter-mapping>


# eclusions配置
经常需要排除一些不必要的url，比如*.js,/jslib/*等等。配置在init-param中。比如：

     	<init-param>
      		<param-name>exclusions</param-name>
      		<param-value>*.js,*.gif,*.jpg,*.png,*.css,*.ico,/druid/*</param-value>
      	</init-param>

# sessionStatMaxCount配置
缺省sessionStatMaxCount是100,000，也就是10万个。你可以按需要进行配置，比如：

     	<init-param>
      		<param-name>sessionStatMaxCount</param-name>
      		<param-value>1000</param-value>
      	</init-param>

# sessionStatEnable配置
你可以关闭session统计功能，比如：

     	<init-param>
      		<param-name>sessionStatEnable</param-name>
      		<param-value>false</param-value>
      	</init-param>
