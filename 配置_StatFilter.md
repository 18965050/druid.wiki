Druid内置提供一个StatFilter，用于统计监控信息。

# 1. 别名配置
StatFilter的别名是stat，这个别名映射配置信息保存在druid-xxx.jar!/META-INF/druid-filter.properties。

在spring中使用别名配置方式如下：

      <bean id="dataSource" class="com.alibaba.druid.pool.DruidDataSource" init-method="init" destroy-method="close">
      	... ...
      	<property name="filters" value="stat" />
      </bean>

# 2. 组合配置
StatFilter可以和其他的Filter配置使用，比如：

      <bean id="dataSource" class="com.alibaba.druid.pool.DruidDataSource" init-method="init" destroy-method="close">
      	... ...
      	<property name="filters" value="stat,log4j" />
      </bean>

在上面的配置中，StatFilter和Log4jFilter组合使用。
