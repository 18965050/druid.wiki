这个测试的目的是验证当前常用数据库连接池的性能。

# testcase

      Connection conn = dataSource.getConnection();
      conn.close();

* test code
https://github.com/AlibabaTech/druid/blob/master/src/test/java/com/alibaba/druid/benckmark/pool/Case1.java

测试执行申请归还连接1,000,000（一百万）次总耗时性能对比。

#环境
* OS linux 3.5.0-19-generic X86_64
* CPU XEON E5-2450 双路共16核32物理线程
* Memory 48G

# JDK 1.7.0_10测试结果
<table>
<tr><td>数据库连接池</td><td>1 thread</td><td>2 threads</td><td>5 threads</td><td>10 threads</td><td>20 threads</td><td>50 threads</td><td>100 threads</td></tr>
<tr><td>druid</td><td>309</td><td>605</td><td>1,028</td><td>947</td><td>962</td><td>897</td><td>1,238</td></tr>
<tr><td>dbcp</td><td>924</td><td>1,461</td><td>4,062</td><td>4,030</td><td>4,908</td><td>5,505</td><td>14,517</td></tr>
<tr><td>boneCP</td><td>3,047</td><td>2,055</td><td>2,549</td><td>3,821</td><td>6,367</td><td>12,865</td><td>18,832</td></tr>
<tr><td>c3p0</td><td>4,018</td><td>8,206</td><td>8,897</td><td>10,667</td><td>12,367</td><td>25,822</td><td>38,681</td></tr>
<tr><td>proxool</td><td>6912</td><td>4,714</td><td>4,851</td><td>11,908(11连接)</td><td>16,066(抛异常)</td><td>19,568(抛异常)</td><td>18,036(抛异常)</td></tr>
<tr><td>tomcat-jdbc</td><td>400</td><td>740</td><td>1,811</td><td>1,707</td><td>1,618</td><td>1,624</td><td>11,905</td></tr>
<tr><td>jboss-datasource</td><td>1,369</td><td>1,105</td><td>4,002</td><td>3,089</td><td>3,483</td><td>3,665</td><td>11,782</td></tr>
</table>
## 结果分析
1. proxool的并发模型完全不靠谱，10个并发时创建了10个连接，在20个并发时，抛IndexOutOfBoundsException等异常。