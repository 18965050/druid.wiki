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