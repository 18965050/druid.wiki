SQL Parser是Druid的一个重要组成部分，Druid内置使用SQL Parser来实现防御SQL注入（WallFilter）、合并统计没有参数化的SQL(StatFilter的mergeSql)。

Druid的SQL Parser是手工编写，高性能，易于使用和扩展，支持语法完备。

h1. 各种语法支持
目前对各种数据库的支持如下：
<table>
<tr><td>数据库</td><td>DML</td><td>DDL</td></tr>
<tr><td>mysql</td><td>完全支持</td><td>支持大部分</td></tr>
<tr><td>oracle</td><td>大部分</td><td>支持大部分</td></tr>
<tr><td>postgresql</td><td>完全支持</td><td>支持大部分</td></tr>
<tr><td>sql server</td><td>支持常用的</td><td>支持常用的ddl</td></tr>
</table>

druid还缺省支持sql-92标准的语法，所以也部分支持其他数据库的sql语法。