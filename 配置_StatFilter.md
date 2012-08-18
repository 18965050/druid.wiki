Druid内置提供一个StatFilter，用于统计监控信息。

# 1. 别名配置
StatFilter的别名是stat，这个别名映射配置信息保存在druid-xxx.jar!/META-INF/druid-filter.properties。

在spring中使用别名配置方式如下：

      <bean id="dataSource" class="com.alibaba.druid.pool.DruidDataSource" init-method="init" destroy-method="close">
      	... ...
      	<property name="filters" value="stat" />
      </bean>

