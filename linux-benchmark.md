这个测试的目的是验证当前常用数据库连接池的性能。

#环境
* OS linux 3.5.0-19-generic X86_64
* CPU 16核32物理线程
* Memory 48G
<table>
<tr><td>数据库连接池</td><td>1 thread</td><td>2 threads</td><td>5 threads</td></tr>
<tr><td>druid</td><td>309</td><td></td><td></td></tr>
<tr><td>dbcp</td><td>924</td><td></td><td></td></tr>
<tr><td>boneCP</td><td>3,047</td><td></td><td></td></tr>
<tr><td>c3p0</td><td>4,018</td><td></td><td></td></tr>
<tr><td>proxool</td><td>6912</td><td></td><td></td></tr>
<tr><td>tomcat-jdbc</td><td>400</td><td></td><td></td></tr>
<tr><td>jboss-datasource</td><td>1,369</td><td></td><td></td></tr>
</table>