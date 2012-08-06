以下是Oracle内部API的介绍
# Oracle Driver

      package oracle.jdbc;
      public class OracleDriver {
            int getMajorVersion();
            int getMinorVersion();
      }

<table>
<tr><th>Driver Version</th><th>MajorVersion</th><th>MinorVersion</th></tr>
<tr><td></td><td></td><td></td></tr>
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