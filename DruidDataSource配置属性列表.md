<table>
<tr><td>配置</td><td>缺省值</td><td>说明</td></tr>
<tr><td>name</td><td></td>
<td>配置这个属性的意义在于，如果存在多个数据源，监控的时候可以通过名字来区分开来。<br/>如果没有配置，将会生成一个名字，格式是："DataSource-" + System.identityHashCode(this)
</td></tr>

<tr><td>jdbcUrl</td><td></td><td>连接数据库的url，不同数据库不一样。例如：<br/>
mysql : jdbc:mysql://10.20.153.104:3306/druid2 <br/>
oracle : jdbc:oracle:thin:@10.20.149.85:1521:ocnauto
</td>
</tr>

<tr><td>username</td><td></td><td>连接数据库的用户名</td></tr>
<tr><td>password</td><td></td>
<td>连接数据库的密码。如果你不希望密码直接写在配置文件中，可以使用ConfigFilter。详细看这里：https://github.com/AlibabaTech/druid/wiki/%E4%BD%BF%E7%94%A8ConfigFilter 
</td></tr>

<tr><td>driverClassName</td><td>根据url自动识别</td>
<td>这一项可配可不配，如果不配置druid会根据url自动识别dbType，然后选择相应的driverClassName</td></tr>

<tr><td>initialSize</td><td></td><td></td></tr>
<tr><td>maxActive</td><td></td><td></td></tr>
<tr><td>maxIdle</td><td></td><td></td></tr>
<tr><td>minIdle</td><td></td><td></td></tr>
<tr><td>maxWait</td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td></tr>
</table>