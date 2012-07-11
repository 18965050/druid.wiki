在META-INF/druid-filter.properties文件中配置Filter的别名。

<table>
<tr><td>Filter类名</td><td>别名</td></tr>
<tr><td>default</td><td>com.alibaba.druid.filter.stat.StatFilter</td></tr>
<tr><td>stat</td><td>com.alibaba.druid.filter.stat.StatFilter</td></tr>
<tr><td>mergeStat</td><td>com.alibaba.druid.filter.stat.MergeStatFilter</td></tr>
<tr><td>encoding</td><td>com.alibaba.druid.filter.encoding.EncodingConvertFilter</td></tr>
<tr><td>log4j</td><td>com.alibaba.druid.filter.logging.Log4jFilter</td></tr>
<tr><td>slf4j</td><td>com.alibaba.druid.filter.logging.Slf4jLogFilter</td></tr>
<tr><td>commonlogging</td><td>com.alibaba.druid.filter.logging.CommonsLogFilter</td></tr>
</table>