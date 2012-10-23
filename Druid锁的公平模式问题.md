锁的公平和效率是一个需要平衡的问题。

|| 版本 || 处理方式 ||
| 0.2.3之前 | unfair |
| 0.2.3 ~ 0.2.6 | fair |
| 0.2.7 | 通过构造函数传入参数指定fair或者unfair，缺省fair |
| 0.2.8 | 缺省unfair，通过构造函数传入参数指定fair或者unfair，如果DruidDataSource还没有初始化，修改maxWait大于0，自动转换为fair模式 |

