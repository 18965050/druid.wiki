以下是Oracle内部API的介绍
# Oracle Driver

      package oracle.jdbc;
      public class OracleDriver {
            int getMajorVersion();
            int getMinorVersion();
      }

## 驱动选择
Oracle Driver的驱动分四种：
<table>
<tr><th>驱动</th><th>版本范围</th><th>for JDK版本</th></tr>
<tr><td>class12</td><td>8.1.x,9.0.x,9.2.0.x,10.1.0.x,10.2.0.x</td><td>for use with JDK 1.2 and JDK 1.3</td></tr>
<tr><td>ojdbc14</td><td>9.2.0.x,10.1.0.x,10.2.0.x</td><td>use with JDK 1.4 and 1.5</td></tr>
<tr><td>ojdbc5</td><td>11.1.0.x,11.2.0.x</td><td>for use with JDK 1.5</td></tr>
<tr><td>ojdbc6</td><td>11.1.0.x,11.2.0.x</td><td>for use with JDK 1.6</td></tr>
</table>
根据Oracle服务器版本和JDK版本选择相应的Oracle Driver。

## 版本信息
在Oracle 10.2.0.x版本之前，Oracle Driver返回的MajorVersion和MinorVersion都是不规范的，返回的值分别是1和0。
<table>
<tr><th>Driver Version</th><th>MajorVersion</th><th>MinorVersion</th></tr>
<tr><td>classes12-9.2.0.x</td><td>1</td><td>0</td></tr>
<tr><td>classes12-10.1.0.x</td><td>1</td><td>0</td></tr>
<tr><td>classes12-10.2.0.x</td><td>10</td><td>2</td></tr>
<tr><td>ojdbc14-9.2.0.x</td><td>1</td><td>0</td></tr>
<tr><td>ojdbc14-10.1.0.x</td><td>1</td><td>0</td></tr>
<tr><td>ojdbc14-10.2.0.x</td><td>10</td><td>2</td></tr>
</table>

# Internal OraclePreparedStatement

      package oracle.jdbc.internal;
      
      public interface OraclePreparedStatement {
            void enterExplicitCache() throws java.sql.SQLException;
            void enterImplicitCache() throws java.sql.SQLException;
            void exitExplicitCacheToActive() throws java.sql.SQLException;
            void exitExplicitCacheToClose() throws java.sql.SQLException;
            void exitImplicitCacheToActive() throws java.sql.SQLException;
            void exitImplicitCacheToClose() throws java.sql.SQLException;
            void setCheckBindTypes(boolean arg0);
            void setInternalBytes(int arg0, byte[] arg1, int arg2) throws java.sql.SQLException;
      }