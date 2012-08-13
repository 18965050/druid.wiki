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
