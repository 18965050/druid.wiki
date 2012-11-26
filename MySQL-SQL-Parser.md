Druid的目标是支持所有的mysql语法，目前已经实现大部分，只差部分不常用的ddl。

# DML支持情况
Druid SQL Parser支持所有的mysql DML

# DDL支持列表
<table>
<tr><td>语句</td><td>是否支持</td></tr>
<tr><td>ALTER DATABASE</td><td>否</td></tr>
<tr><td>ALTER EVENT</td><td>否</td></tr>
<tr><td>ALTER FUNCTION</td><td>否</td></tr>
<tr><td>ALTER SERVEr</td><td>否</td></tr>
<tr><td>ALTER TABLE</td><td>部分</td></tr>
<tr><td>ALTER VIEW</td><td>否</td></tr>
<tr><td>CREATE DATABASE</td><td>否</td></tr>
<tr><td>CREATE EVENT</td><td>否</td></tr>
<tr><td>CREATE FUNCTION</td><td>否</td></tr>
<tr><td>CREATE INDEX</td><td>是</td></tr>
<tr><td>CREATE TRIGGER</td><td>否</td></tr>
<tr><td>CREATE TABLE</td><td>否</td></tr>
<tr><td>CREATE TRIGGER</td><td>否</td></tr>
<tr><td>CREATE VIEW</td><td>是</td></tr>
<tr><td>DROP DATABASE</td><td>否</td></tr>
<tr><td>DROP EVENT</td><td>否</td></tr>
<tr><td>DROP FUNCTION</td><td>否</td></tr>
<tr><td>DROP INDEX</td><td>是</td></tr>
<tr><td>DROP PROCEDURE</td><td>否</td></tr>
<tr><td>DROP SERVER</td><td>否</td></tr>
<tr><td>DROP TABLE</td><td>是</td></tr>
<tr><td>DROP TRIGGER</td><td>否</td></tr>
<tr><td>DROP USER</td><td>是</td></tr>
<tr><td>DROP VIEW</td><td>是</td></tr>
<tr><td>RENAME TABLE</td><td>是</td></tr>
<tr><td>TRUNCATE TABLE</td><td>是</td></tr>
</table>