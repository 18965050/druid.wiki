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
<tr>
<td>
postgres
</td>
<td>
META-INF/druid/wall/postgres
</td>
</tr>
</table>
从配置目录中以下文件中读取配置：

      deny-variant.txt
      deny-schema.txt
      deny-function.txt
      deny-table.txt
      deny-object.txt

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


# WallConfig详细说明

## 本身的配置
<table>
<tr>
<th>配置项</th>
<th>缺省值</th>
</tr>
<tr>
<td>
dir	 
</td>
<td>
按照dbType分别配置: <br>
mysql : META-INF/druid/wall/mysql  <br/>
oracle : META-INF/druid/wall/oracle   <br/>
sqlserver : META-INF/druid/wall/sqlserver  <br/>	 
</td>
</tr>
</table>

## 拦截配置－语句
<table>
<tr>
<th>配置项</th>
<th>缺省值</th>
<th>描述</th>
</tr>
<tr>
<td>selelctAllow</td><td>true</td><td>是否允许执行SELECT语句</td>
</tr>
<tr>
<td>selectAllColumnAllow</td><td>true</td><td>是否允许执行SELECT * FROM T这样的语句。如果设置为false，不允许执行select * from t，但select * from (select id, name from t) a。这个选项是防御程序通过调用select *获得数据表的结构信息。
</td>
</tr>
<tr>
<td>selectIntoAllow</td><td>true</td><td>SELECT查询中是否允许INTO字句</td>
</tr>
<tr>
<td>deleteAllow</td><td>true</td><td>是否允许执行DELETE语句</td>
</tr>
<tr>
<td>updateAllow</td><td>true</td><td>是否允许执行UPDATE语句</td>
</tr>
<tr>
<td>insertAllow</td><td>true</td><td>是否允许执行INSERT语句</td>
</tr>
<tr>
<td>replaceAllow</td><td>true</td><td>是否允许执行REPLACE语句</td>
</tr>
<tr>
<td>mergeAllow</td><td>true</td><td>是否允许执行MERGE语句，这个只在Oracle中有用</td>
</tr>
<tr>
<td>callAllow</td><td>true</td><td>是否允许通过jdbc的call语法调用存储过程</td>
</tr>
<tr>
<td>setAllow</td><td>true</td><td>是否允许使用SET语法</td>
</tr>
<tr>
<td>truncateAllow</td><td>true</td><td>truncate语句是危险，缺省打开，若需要自行关闭</td>
</tr>
<tr>
<td>createTableAllow</td><td>true</td><td>是否允许创建表</td>
</tr>
<tr>
<td>alterTableAllow</td><td>true</td><td>是否允许执行Alter Table语句</td>
</tr>
<tr>
<td>dropTableAllow</td><td>true</td><td>是否允许修改表</td>
</tr>
<tr>
<td>commentAllow</td><td>false</td><td>是否允许语句中存在注释，Oracle的用户不用担心，Wall能够识别hints和注释的区别</td>
</tr>
<tr>
<td>noneBaseStatementAllow</td><td>false</td><td>是否允许非以上基本语句的其他语句，缺省关闭，通过这个选项就能够屏蔽DDL。</td>
</tr>
<tr>
<td>multiStatementAllow</td><td>false</td><td>是否允许一次执行多条语句，缺省关闭</td>
</tr>
<tr>
<td>useAllow</td><td>true</td><td>是否允许执行mysql的use语句，缺省打开</td>
</tr>
<tr>
<td>describeAllow</td><td>true</td><td>是否允许执行mysql的describe语句，缺省打开</td>
</tr>
<tr>
<td>showAllow</td><td>true</td><td>是否允许执行mysql的show语句，缺省打开</td>
</tr>
<tr>
<td>commitAllow</td><td>true</td><td>是否允许执行commit操作</td>
</tr>
<tr>
<td>rollbackAllow</td><td>true</td><td>是否允许执行roll back操作</td>
</tr>
</table>
如果把selectIntoAllow、deleteAllow、updateAllow、insertAllow、mergeAllow都设置为false，这就是一个只读数据源了。
## 拦截配置－永真条件
<table>
<tr>
<td>配置项</td><td>缺省值</td><td>描述</td>
</tr>
<tr>
<td>selectWhereAlwayTrueCheck</td><td>true</td><td>检查SELECT语句的WHERE子句是否是一个永真条件</td>
</tr>
<td>selectHavingAlwayTrueCheck</td><td>true</td><td>检查SELECT语句的HAVING子句是否是一个永真条件</td>
</tr>
<tr>
<td>deleteWhereAlwayTrueCheck</td><td>true</td><td>检查DELETE语句的WHERE子句是否是一个永真条件</td>
</tr>
<tr>
<td>deleteWhereNoneCheck</td><td>false</td><td>检查DELETE语句是否无where条件，这是有风险的，但不是SQL注入类型的风险</td>
</tr>
<tr>
<td>updateWhereAlayTrueCheck</td><td>true</td><td>检查UPDATE语句的WHERE子句是否是一个永真条件</td>
</tr>
<tr>
<td>updateWhereNoneCheck</td><td>false</td><td>检查UPDATE语句是否无where条件，这是有风险的，但不是SQL注入类型的风险</td>
</tr>
<tr>
<td>conditionAndAlwayTrueAllow</td><td>false</td><td>检查查询条件(WHERE/HAVING子句)中是否包含AND永真条件</td>
</tr>
<tr>
<td>conditionAndAlwayFalseAllow</td><td>false</td><td>检查查询条件(WHERE/HAVING子句)中是否包含AND永假条件</td>
</tr>
<tr>
<td>conditionLikeTrueAllow</td><td>true</td><td>检查查询条件(WHERE/HAVING子句)中是否包含LIKE永真条件</td>
</tr>
</tr>
</table>

## 其他拦截配置
<table>
<tr>
<td>配置项</td><td>缺省值</td><td>描述</td>
</tr>
<tr>
<td>selectIntoOutfileAllow</td><td>false</td><td>SELECT ... INTO OUTFILE 是否允许，这个是mysql注入攻击的常见手段，缺省是禁止的</td>
</tr>
<tr>
<td>selectUnionCheck</td><td>true</td><td>检测SELECT UNION</td>
</tr>
<tr>
<td>selectMinusCheck</td><td>true</td><td>检测SELECT MINUS</td>
</tr>
<tr>
<td>selectExceptCheck</td><td>true</td><td>检测SELECT EXCEPT</td>
</tr>
<tr>
<td>selectIntersectCheck</td><td>true</td><td>检测SELECT INTERSECT</td>
</tr>
<tr>
<td>mustParameterized</td><td>false</td><td>是否必须参数化，如果为True，则不允许类似WHERE ID = 1这种不参数化的SQL</td>
</tr>
<tr>
<td>strictSyntaxCheck</td><td>true</td><td>是否进行严格的语法检测，Druid SQL Parser在某些场景不能覆盖所有的SQL语法，出现解析SQL出错，可以临时把这个选项设置为false，同时把SQL反馈给Druid的开发者。</td>
</tr>
<tr>
<td>conditionOpXorAllow</td><td>false</td><td>查询条件中是否允许有XOR条件。XOR不常用，很难判断永真或者永假，缺省不允许。</td>
</tr>
<tr>
<td>conditionOpBitwseAllow</td><td>true</td><td>查询条件中是否允许有"&"、"~"、"|"、"^"运算符。</td>
</tr>
<tr>
<td>conditionDoubleConstAllow</td><td>false</td><td>查询条件中是否允许连续两个常量运算表达式</td>
</tr>
<tr>
<td>minusAllow</td><td>true</td><td>是否允许SELECT * FROM A MINUS SELECT * FROM B这样的语句</td>
</tr>
<tr>
<td>intersectAllow</td><td>true</td><td>是否允许SELECT * FROM A INTERSECT SELECT * FROM B这样的语句</td>
</tr>
<tr>
<td>constArithmeticAllow</td><td>true</td><td>拦截常量运算的条件，比如说WHERE FID = 3 - 1，其中"3 - 1"是常量运算表达式。</td>
</tr>
<tr>
<td>limitZeroAllow</td><td>false</td><td>是否允许limit 0这样的语句</td>
</tr>
</table>

## 禁用对象检测配置
<table>
<tr>
<td>配置项</td><td>缺省值</td><td>描述</td>
</tr>
<tr>
<td>tableCheck</td><td>true</td><td>检测是否使用了禁用的表</td>
</tr>
<tr>
<td>schemaCheck</td><td>true</td><td>检测是否使用了禁用的Schema</td>
</tr>
<tr>
<td>functionCheck</td><td>true</td><td>检测是否使用了禁用的函数</td>
</tr>
<tr>
<td>objectCheck</td><td>true</td><td>检测是否使用了“禁用对对象”</td>
</tr>
<tr>
<td>variantCheck</td><td>true</td><td>检测是否使用了“禁用的变量”</td>
</tr>
<tr>
<td>readOnlyTables</td><td>空</td><td>指定的表只读，不能够在SELECT INTO、DELETE、UPDATE、INSERT、MERGE中作为"被修改表"出现<</td>
</tr>
</table>

## Jdbc相关配置
<table>
<tr>
<td>配置项</td><td>缺省值</td><td>描述</td>
</tr>
<tr>
<td>metadataAllow</td><td>true</td><td>是否允许调用Connection.getMetadata方法，这个方法调用会暴露数据库的表信息</td>
</tr>
<tr>
<td>wrapAllow</td><td>true</td><td>是否允许调用Connection/Statement/ResultSet的isWrapFor和unwrap方法，这两个方法调用，使得有办法拿到原生驱动的对象，绕过WallFilter的检测直接执行SQL。</td>
</tr>
</table>

## WallFiler配置说明
<table>
<tr>
<td>配置项</td><td>缺省值</td><td>描述</td>
</tr>
<tr>
<td>logViolation</td><td>false</td><td>对被认为是攻击的SQL进行LOG.error输出</td>
</tr>
<tr>
<td>throwException</td><td>true</td><td>对被认为是攻击的SQL抛出SQLExcepton</td>
</tr>
<tr>
<td>config</td><td></td><td></td>
</tr>
<tr>
<td>provider</td><td></td><td></td>
</tr>
</table>
刚开始引入WallFilter的时候，把logViolation设置为true，而throwException设置为false。就可以观察是否存在违规的情况，同时不影响业务运行。