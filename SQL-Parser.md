SQL Parser是Druid的一个重要组成部分，Druid内置使用SQL Parser来实现防御SQL注入（[WallFilter](https://github.com/alibaba/druid/wiki/%E7%AE%80%E4%BB%8B_WallFilter)）、合并统计没有参数化的SQL([StatFilter](https://github.com/alibaba/druid/wiki/%E9%85%8D%E7%BD%AE_StatFilter)的mergeSql)、[SQL格式化](https://github.com/alibaba/druid/wiki/SQL%E6%A0%BC%E5%BC%8F%E5%8C%96)、分库分表。

#  各种语法支持
Druid的sql parser是目前支持各种数据语法最完备的SQL Parser。目前对各种数据库的支持如下：
<table>
<tr><td>数据库</td><td>DML</td><td>DDL</td></tr>
<tr><td>odps</td><td>完全支持</td><td>完全支持</td></tr>
<tr><td>mysql</td><td>完全支持</td><td>完全支持</td></tr>
<tr><td>oracle</td><td>大部分</td><td>支持大部分</td></tr>
<tr><td>postgresql</td><td>完全支持</td><td>支持大部分</td></tr>
<tr><td>sql server</td><td>支持常用的</td><td>支持常用的ddl</td></tr>
<tr><td>db2</td><td>支持常用的</td><td>支持常用的ddl</td></tr>
</table>

druid还缺省支持sql-92标准的语法，所以也部分支持其他数据库的sql语法。

# 性能
Druid的SQL Parser是手工编写，性能是antlr、javacc之类工具生成的数倍甚至10倍以上。

      SELECT ID, NAME, AGE FROM USER WHERE ID = ?

这样的SQL，druid parser处理大约是5us，也就是每秒中可以处理20万次。

* 测试代码看这里： https://github.com/alibaba/druid/blob/master/src/test/java/com/alibaba/druid/benckmark/sql/MySqlPerfTest.java

# Druid SQL Parser的代码结构
Druid SQL Parser分三个模块：
* Parser
* AST
* Visitor

## parser
parser是将输入文本转换为ast（抽象语法树），parser有包括两个部分，Parser和Lexer，其中Lexer实现词法分析，Parser实现语法分析。

## AST
AST是Abstract Syntax Tree的缩写，也就是抽象语法树。AST是parser输出的结果。

## Visitor
Visitor是遍历AST的手段，是处理AST最方便的模式，Visitor是一个接口，有缺省什么都没做的实现VistorAdapter。

我们可以实现不同的Visitor来满足不同的需求，Druid内置提供了如下Visitor: 
* OutputVisitor用来把AST输出为字符串
* WallVisitor来分析SQL语意来防御SQL注入攻击
* ParameterizedOutputVisitor用来合并未参数化的SQL进行统计
* [EvalVisitor](https://github.com/alibaba/druid/wiki/EvalVisitor) 用来对SQL表达式求值
* ExportParameterVisitor用来提取SQL中的变量参数
* SchemaStatVisitor用来统计SQL中使用的表、字段、过滤条件、排序表达式、分组表达式

## 方言
SQL-92、SQL-99等都是标准SQL，mysql/oracle/pg/sqlserver/odps等都是方言，也就是dialect。parser/ast/visitor都需要针对不同的方言进行特别处理。