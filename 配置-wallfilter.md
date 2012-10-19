这个文档提供基于Spring的各种配置方式
# 使用缺省配置的WallFilter

      <bean id="dataSource" class="com.alibaba.druid.pool.DruidDataSource" init-method="init" destroy-method="close">
          ...
          <property name="filters" value="wall"/>
      </bean>

# 结合其他Filter一起使用
WallFilter可以结合其他Filter一起使用，例如：

      <bean id="dataSource" class="com.alibaba.druid.pool.DruidDataSource" init-method="init" destroy-method="close">
          ...
          <property name="filters" value="wall,stat"/>
      </bean>

这样，拦截检测的时间不在StatFilter统计的SQL执行时间内。

如果希望StatFilter统计的SQL执行时间内，则使用如下配置

      <bean id="dataSource" class="com.alibaba.druid.pool.DruidDataSource" init-method="init" destroy-method="close">
          ...
          <property name="filters" value="stat,wall"/>
      </bean>

# 指定dbType
有时候，一些应用框架做了自己的JDBC Proxy Driver，是的DruidDataSource无法正确识别数据库的类型，则需要特别指定，如下：

      <bean id="wall-filter" class="com.alibaba.druid.wall.WallFilter">
          <property name="dbType" value="mysql" />
      </bean>
 
      <bean id="dataSource" class="com.alibaba.druid.pool.DruidDataSource" init-method="init" destroy-method="close">
          ...
          <property name="proxyFilters">
              <list>
                  <ref bean="wall-filter"/>
              </list>
          </property>
      </bean>

# 指定配置装载的目录
缺省情况下，配置装载的目录如下：
<table>
<tr>
<th>数据库类型</th>
<th>目录</th>
</tr>
<tr>
<td>mysql</td>
<td>META-INF/druid/wall/mysql</td>
</tr>
<tr>
<td>
oracle
</td>
<td>
META-INF/druid/wall/oracle
</td>
</tr>
<tr>
<td>
sqlserver
</td>
<td>
META-INF/druid/wall/sqlserver
</td>
</tr>
</table>
从配置目录中以下文件中读取配置：

      permit-variant.txt
      permit-schema.txt
      permit-function.txt
      permit-table.txt
      permit-object.txt

指定配置装载的目录是可以指定，例如：

      <bean id="wall-filter-config" class="com.alibaba.druid.wall.WallConfig" init-method="init">
          <!-- 指定配置装载的目录  -->
          <property name="dir" value="META-INF/druid/wall/mysql" />
      </bean>
       
      <bean id="wall-filter" class="com.alibaba.druid.wall.WallFilter">
          <property name="dbType" value="mysql" />
          <property name="config" ref="wall-filter-config" />
      </bean>
       
      <bean id="dataSource" class="com.alibaba.druid.pool.DruidDataSource" init-method="init" destroy-method="close">
          ...
          <property name="proxyFilters">
              <list>
                  <ref bean="wall-filter"/>
              </list>
          </property>
      </bean>
