Druid提供了大量监控数据，这些监控数据如果只保存在内存中，重启之后就会丢失。而且无法集中查看多台机器的信息。所以需要提供一个内置的存储实现。

# 概念
<table>
<tr><td>概念</td><td>说明</td></tr>
<tr><td>domain</td><td>不同的domain数据互相隔离，domain的概念存在，使得druid-monitor能够支持云监控</td></tr>
<tr><td>app</td><td>app存在与domain下，每个app可以部署多个集群（cluster）</td></tr>
<tr><td>cluster</td><td>cluster是app部署的一套环境，cluster包含多个instance</td></tr>
<tr><td>instance</td><td>instance包含的信息有name（可以为空）、host（主机名称）、ip、pid（进程ID）</td></tr>
</table>