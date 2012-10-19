这个文档提供基于Spring的各种配置方式
# 使用缺省配置的WallFilter
<pre>
      <bean id="dataSource" class="com.alibaba.druid.pool.DruidDataSource" init-method="init" destroy-method="close">
          ...
          <property name="filters" value="wall"/>
      </bean>
</pre>