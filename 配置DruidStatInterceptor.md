Druid提供了Spring和Jdbc的关联监控。

# 配置spring
com.alibaba.druid.support.spring.stat.DruidStatInterceptor是一个标准的Spring MethodInterceptor。可以灵活进行AOP配置。
## 按类型拦截配置
      
      <bean id="druid-stat-interceptor"
      	class="com.alibaba.druid.support.spring.stat.DruidStatInterceptor">
      </bean>
      
      <bean id="druid-type-proxyCreator" class="com.alibaba.druid.support.spring.stat.BeanTypeAutoProxyCreator">
      	<!-- 所有ABCInterface的派生类被拦截监控  -->
      	<property name="targetBeanType" value="xxxx.ABCInterface" />
      	<property name="interceptorNames">
      		<list>
      			<value>druid-stat-interceptor</value>
      		</list>
      	</property>
      </bean>

## 方法名正则匹配拦截配置

      <bean id="druid-stat-interceptor"
      	class="com.alibaba.druid.support.spring.stat.DruidStatInterceptor">
      </bean>

	<bean id="druid-stat-pointcut" class="org.springframework.aop.support.JdkRegexpMethodPointcut"
		scope="prototype">
		<property name="patterns">
			<list>
				<value>com.alibaba.dragoon.master.service.*</value>
			</list>
		</property>
	</bean>
	<aop:config>
		<aop:advisor advice-ref="druid-stat-interceptor"
			pointcut-ref="dragoon-service-pointcut" />
	</aop:config>