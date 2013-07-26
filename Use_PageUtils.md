PageUtils是基于Druid SQL Parser实现的分页SQL自动生成类。目前支持MySql、Oracle、DB2、SQL Server四种数据库类型。

# count函数
      
      import com.alibaba.druid.sql.PagerUtils;
      import com.alibaba.druid.util.JdbcConstants;
      
      String sql = "select * from t";
      String result = PagerUtils.count(sql, JdbcConstants.MYSQL);
      
