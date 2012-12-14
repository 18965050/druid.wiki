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
* JDK 1.7.0_10

# 1 threads
<table
<tr><td></td><td>耗时（毫秒）</td><td>物理连接创建次数</td><td>有错误</td></tr>
<tr><td>druid</td><td>273</td><td>10</td><td></td></tr>
<tr><td>tomcat-jdbc</td><td>398</td><td>10</td><td></td></tr>
<tr><td>dbcp</td><td>636</td><td>11</td><td></td></tr>
<tr><td>jboss-datasource</td><td>1,470</td><td>10</td><td></td></tr>
<tr><td>boneCP</td><td>3,070</td><td>51</td><td></td></tr>
<tr><td>c3p0</td><td>4,035</td><td>50</td><td></td></tr>
<tr><td>proxool</td><td>4,983</td><td>10</td><td></td></tr>
</table>
## 结果分析
1. druid性能最优，并且工作状态正常。
2. dbcp会创建11个物理连接，超过initialSize和minPoolSize一个。
3. boneCP和c3p0完全不遵循minPoolSize的配置。
4. proxool性能最差。
5. 单线模式下，都没有抛异常。但工作状态符合预期的有druid/tomcat-jdbc/jboss-datasource/proxool，不符合期待的是dbcp/boncCP/c3p0。

# 2 threads
<table
<tr><td></td><td>耗时（毫秒）</td><td>物理连接创建次数</td><td>有错误</td></tr>
<tr><td>druid</td><td>931</td><td>10</td><td></td></tr>
<tr><td>tomcat-jdbc</td><td>2,157</td><td>10</td><td></td></tr>
<tr><td>dbcp</td><td>4,012</td><td>11</td><td></td></tr>
<tr><td>jboss-datasource</td><td>2,499</td><td>10</td><td></td></tr>
<tr><td>boneCP</td><td>2,324</td><td>51</td><td></td></tr>
<tr><td>c3p0</td><td>6,429</td><td>50</td><td></td></tr>
<tr><td>proxool</td><td>5,462</td><td>10</td><td></td></tr>
</table>

# 5 threads
<table
<tr><td></td><td>耗时（毫秒）</td><td>物理连接创建次数</td><td>有错误</td></tr>
<tr><td>druid</td><td>1,116</td><td>10</td><td></td></tr>
<tr><td>tomcat-jdbc</td><td>1,815</td><td>10</td><td></td></tr>
<tr><td>dbcp</td><td>3,918</td><td>11</td><td></td></tr>
<tr><td>jboss-datasource</td><td>3,624</td><td>10</td><td></td></tr>
<tr><td>boneCP</td><td>2,697</td><td>51</td><td></td></tr>
<tr><td>c3p0</td><td>8,481</td><td>50</td><td></td></tr>
<tr><td>proxool</td><td>3,312</td><td>10</td><td></td></tr>
</table>