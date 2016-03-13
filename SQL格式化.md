Druid SQL Parser提供了格式化代码的工具类。

# MySQL 格式化
```java
import com.alibaba.druid.sql.SQLUtils;

String sql = "update t set name = 'x' where id < 100 limit 10";
String formattedSql = SQLUtils.format(sql, JdbcConstants.MYSQL);
String formattedSql_lcase = SQLUtils.format(sql, JdbcConstants.MYSQL, SQLUtils.DEFAULT_LCASE_FORMAT_OPTION);
System.out.println(formattedSql); // 缺省大写格式
System.out.println(formattedSql_lcase); // 小写格式
```
输出格式化后的结果：
```sql
-- 这是缺省的大写格式
UPDATE t
SET name = 'x'
WHERE id < 100
LIMIT 10

-- 这是小写格式
update t
set name = 'x'
where id < 100
limit 10
```

# 格式化的工具类API
```java
package com.alibaba.druid.sql;

public class SQLUtils {
    String format(String sq, String dbType);
    String format(String sq, String dbType, FormatOption option);
}
```