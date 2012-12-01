这是一个mock环境的性能测试。

# 执行1,000,000（一百万）次总耗时性能对比
<table>
<tr><td>连接池</td><td>单线程耗时(毫秒)</td><td>耗时(毫秒)</td></tr>
<tr><td>Druid</td><td>1,075</td><td>1,535</td></tr>
<tr><td>tomcat-jdbc</td><td>1,234</td>1,300<td></td></tr>
<tr><td>DBCP</td><td>2,641</td><td>4,999</td></tr>
<tr><td>BoneCP</td><td>2,027</td><td>3,607</td></tr>
<tr><td>C3P0</td><td>18,599</td><td>19,523</td></tr>
<tr><td>Proxool</td><td>21,161</td><td>16,144</td></tr>
<table>