# 保存DruidDataSource的监控记录
DruidDataSource有一个属性timeBetweenLogStatsMillis，配置timeBetweenLogStatsMillis>0之后，DruidDataSource会定期把监控数据输出到日志中。

      <bean id="dataSource" class="com.alibaba.druid.pool.DruidDataSource" init-method="init" destroy-method="close">
      	... ...
      	<property name="timeBetweenLogStatsMillis" value="300000" />
      	... ...
      </bean>

或者通过jvm启动参数来指定，例如：

      -Ddruid.timeBetweenLogStatsMillis=300000

