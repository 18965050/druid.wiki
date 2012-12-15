这个测试的目的是验证当前常用数据库连接池的性能。

# testcase

      Connection conn = dataSource.getConnection();
      PreparedStatement stmt = conn.preparedStatement("select 1");
      ResultSet rs = stmt.executeQuery();
      while (rs.next()) {
      }
      rs.close();
      stmt.close();
      conn.close();

* test code
https://github.com/AlibabaTech/druid/blob/master/src/test/java/com/alibaba/druid/benckmark/pool/Case1.java

* test config
<table>
<tr><td>property</td><td>value</td></tr>
<tr><td>initialSize</td><td>10</td></tr>
<tr><td>minPoolSize</td><td>10</td></tr>
<tr><td>maxPoolSize</td><td>50</td></tr>
</table>

测试各种并发场景下执行申请1,000,000（一百万）次总耗时的性能对比。

#环境
* OS linux 3.5.0-19-generic X86_64
* CPU XEON E5-2450 双路共16核32物理线程
* Memory 48G

这是一台双路至强CPU的工作站，比我之前在mac book pro上做的测试，更接近真实服务器的运行环境。

## JDK 1.6.0_38
<table>
<tr>
<td>数据库连接池</td>
<td>1 thread</td>
<td>2 threads</td>
<td>5 threads</td>
<td>10 threads</td>
<td>20 threads</td>
<td>50 threads</td>
<td>100 threads</td>
</tr>
<tr>
<td>druid</td>
<td>248</td>
<td>710</td>
<td>1,133</td>
<td>1,134</td>
<td>905</td>
<td>1,107</td>
<td>1,468</td>
</tr>
<tr>
<td>dbcp</td>
<td>660</td>
<td>1,522</td>
<td>3,545</td>
<td>4,176</td>
<td>3,671</td>
<td>4,237</td>
<td>14,129</td>
</tr>
<tr>
<td>boneCP</td>
<td>3,522</td>
<td>2,930</td>
<td>2,579</td>
<td>3,745</td>
<td>7,434</td>
<td>11,991</td>
<td>14,584</td>
</tr>
<tr>
<td>c3p0</td>
<td>4,275</td>
<td>9,509</td>
<td>3,371</td>
<td>10,439</td>
<td>13,472</td>
<td>19,848</td>
<td>36,153</td>
</tr>
<tr>
<td>proxool</td>
<td>7,187</td>
<td>7,707</td>
<td>11,037</td>
<td>10,777</td>
<td>15,222(Error)</td>
<td>18,100(Error)</td>
<td>21,547(Error)</td>
</tr>
<tr>
<td>tomcat-jdbc</td>
<td>372</td>
<td>736</td>
<td>1,879</td>
<td>1,727</td>
<td>1,576</td>
<td>1,322</td>
<td>12,545</td>
</tr>
<tr>
<td>jboss-datasource</td>
<td>1,326</td>
<td>1,184</td>
<td>2,928</td>
<td>3,765</td>
<td>3,099</td>
<td>3,278</td>
<td>10,812</td>
</tr>
<table>

## JDK 1.7.0_10
<table>
<tr>
<td>数据库连接池</td>
<td>1 thread</td>
<td>2 threads</td>
<td>5 threads</td>
<td>10 threads</td>
<td>20 threads</td>
<td>50 threads</td>
<td>100 threads</td>
</tr>
<tr>
<td>druid</td>
<td>309</td>
<td>605</td>
<td>1,028</td>
<td>947</td>
<td>962</td>
<td>897</td>
<td>1,238</td>
</tr>
<tr>
<td>dbcp</td>
<td>924</td>
<td>1,461</td>
<td>4,062</td>
<td>4,030</td>
<td>4,908</td>
<td>5,505</td>
<td>14,517</td>
</tr>
<tr>
<td>boneCP</td>
<td>3,047</td>
<td>2,055</td>
<td>2,549</td>
<td>3,821</td>
<td>6,367</td>
<td>12,865</td>
<td>18,832</td>
</tr>
<tr>
<td>c3p0</td>
<td>4,018</td>
<td>8,206</td>
<td>8,897</td>
<td>10,667</td>
<td>12,367</td>
<td>25,822</td>
<td>38,681</td>
</tr>
<tr>
<td>proxool</td>
<td>6912</td>
<td>4,714</td>
<td>4,851</td>
<td>11,908</td>
<td>16,066(Error)</td>
<td>19,568(Error)</td>
<td>18,036(Error)</td>
</tr>
<tr>
<td>tomcat-jdbc</td>
<td>400</td>
<td>740</td>
<td>1,811</td>
<td>1,707</td>
<td>1,618</td>
<td>1,624</td>
<td>11,905</td>
</tr>
<tr>
<td>jboss-datasource</td>
<td>1,369</td>
<td>1,105</td>
<td>4,002</td>
<td>3,089</td>
<td>3,483</td>
<td>3,665</td>
<td>11,782</td>
</tr>
<table>

## 结果分析
1. Druid是性能最好的数据库连接池，tomcat-jdbc和druid性能接近。
2. proxool在激烈并发时会抛异常，完全不靠谱。在并发10的情况下，会使用11或者12个物理连接。
3. c3p0和proxool都相当慢，慢到影响sql执行效率的地步。
4. bonecp性能并不优越，采用LinkedTransferQueue并没有能够获得性能提升。
5. jboss-datasource虽然稳定，但是性能很糟糕
6. boneCP和c3p0完全不遵循minPoolSize的配置，只要有活动请求，就会用到maxPoolSize。
7. bonecp和c3p0存在较大并发时使用的物理连接超过maxPoolSize数量，达到maxPoolSize+1