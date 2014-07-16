本文不详细描述整合到过程，我把可以使用的代码提交到github，后面代码的地址。
<h1>什么是JavaConfig</h1>
JavaConfig就是使用注释来描述Spring Bean配置的组件。Spring使用注释来描述Bean的配置与采用XML相比，因类注释是在一个类源代码中，可以获得类型安全检查的好处。可以良好的支持重构。<br/>
Spring的spring-boot子项目有对JavaConfig的深入支持，官方文档以入门基础为主，深入的文档较少，深入研究需要看源码，作为年轻的项目，还有很长的路要走。[2014-07]

<h1>例子SHD201407-app</h1>
  1 基于maven的项目，整合内容spring4.0.3+hibernate4.3.5+jpa2.1+druid1.0.6+JDK8编写<br/>
  2 Spring的JavaConfig编写代码。<br/>
  3 使用Druid连接池管理数据库连接，druid1.0.6提供的DruidConnectionProvider不适用Hibernate4.3,抛出下面的异常：<br/>
<pre>
  Caused by: java.lang.ClassNotFoundException: org.hibernate.service.jdbc.connections.spi.ConnectionProvider
    at java.net.URLClassLoader$1.run(URLClassLoader.java:372)
    at java.net.URLClassLoader$1.run(URLClassLoader.java:361)
    at java.security.AccessController.doPrivileged(Native Method)
    at java.net.URLClassLoader.findClass(URLClassLoader.java:360)
    at java.lang.ClassLoader.loadClass(ClassLoader.java:424)
    at sun.misc.Launcher$AppClassLoader.loadClass(Launcher.java:308)
    at java.lang.ClassLoader.loadClass(ClassLoader.java:357)
    ... 65 more
</pre>
  在项目中，参考原有实现com.urely.shd2014.DruidConnectionProvider，就可以继续使用。
  
  对JavaConfig整合感兴趣的同学，可以通过下面地址下载源码学习：
  地址：[https://github.com/guocw998/SHD201407-app](https://github.com/guocw998/SHD201407-app)