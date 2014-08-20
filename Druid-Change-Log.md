## 1.0.8
###BudgFix
* 修复create table 语句中字段定义unsigned zerofill解析错误；#598
* 修复外键约束解析错误；#598
* 修复oracle hint语法解析错误；#585
* 修复mysql hint注释解析错误；#598
* 修复select into解析错误。#582
* 个别拼写错误修正。#609

### Improvement
* sqlwall漏报改进：
  修复操作符||导致的永真漏报：如select * from t where id=1 || 1=1； #613 

# 1.0.7
### BugFix
* 修复order by view解析错误；#589
* 支持oracle connect_by_root语法；#587
* 修复sql关键字user做别名时的语法解析错误；#585
* JdbcUtils支持通过“jdbc:sqlserver”识别driver；#579
* 修复insert语句values表达式解析错误；#569
* 修复create table t as select …语法解析错误问题；#567
* 修复个别数值运算表达式解析抛NPE的问题；#569
* 个别拼写错误修正。#576

### Improvement
* sqlwall误报改进：#583
    * 类似行间注释、like语句等warning级别的sql，不拦截。
    * 残缺sql导致的语法解析错误不默认拦截。
* 支持获取连接timeout时重试；#580
* 支持异步填充连接池； #572
* 支持连接池无可用连接时，直接返回，不等待；#572
* 完善sql解析出错信息：解析出错信息输出sql片段。#588
