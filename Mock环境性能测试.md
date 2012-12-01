这是一个mock环境的性能测试。

      Connection conn = dataSource.getConnection();
      conn.close();

Mac OS 
测试执行申请归还连接1,000,000（一百万）次总耗时性能对比。

# 测试环境
<table>
<tr><td>操作系统</td><td>OS X 10.8.2</td></tr>
<tr><td>CPU</td><td>intel i7 2GHz 4核</td></tr>
<tr><td>JVM</td><td>Java HotSpot(TM) 64-Bit Server VM (build 20.12-b01-434, mixed mode)</td></tr>
</table>

# 测试结果
<table>
<tr><td>连接池</td><td>单线程耗时(毫秒)</td><td>2线程耗时(毫秒)</td><td>5线程耗时(毫秒)</td><td>10线程耗时(毫秒)</td><td>20线程耗时(毫秒)</td><td>50线程耗时(毫秒)</td></tr>
<tr><td>Druid</td><td>1,102</td><td>1,509</td><td>1,889</td><td>1,904</td><td>2,027</td><td>1,977</td></tr>
<tr><td>tomcat-jdbc</td><td>1,399</td><td>1,378</td><td>2,257</td><td>2,289</td><td>2,305</td><td>2,503</td>
<tr><td>DBCP</td><td>3,144</td><td>3,834</td><td>6,276</td><td>6,408</td><td>6,563</td><td>6,783</td></tr>
<tr><td>BoneCP</td><td>4,327</td><td>3,598</td><td>3,800</td><td>5,242</td><td>9,402</td><td>19,066</td></tr>
<tr><td>C3P0</td><td>18,570</td><td>19,467</td><td>15,270</td><td>19,294</td><td>28,195</td><td>66,677</td></tr>
<tr><td>Proxool</td><td>16,221</td><td>14,455</td><td>24,688</td><td>38,905</td><td>48,087（抛异常）</td><td>58,238（抛异常）</td></tr></tr>
<table>

# 结论
1. Druid是性能最好的数据库连接池，tomcat-jdbc和druid性能接近。
2. proxool在激烈并发时会抛异常，完全不靠谱。
3. c3p0和proxool都相当慢，慢到影响sql执行效率的地步。