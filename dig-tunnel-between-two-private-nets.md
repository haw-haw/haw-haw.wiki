# Summary
通过在两个私网之间打一条隧道（tunnel）而把他们连接起来的方法，在业界俗称“打洞”。这个恐怕对于大多数中小型企业来讲，都是绕不开的需求。为嘛大型公司没有这种需求呢？因为大公司有钱呀，可以买昂贵的网络设备来做这些事情，甚至于直接租用点对点专线来连接几个不同的私网。对啦，中小公司为嘛有那么多互相隔离的私网呢？这个简单，想想吧，互联网公司租用的IDC是不是有私网？（每个）办公室是不是有单独的私网？如果用了公有云，那么每个公有云是不是也有单独的私网？而把这些网络无缝的连接起来，组成一张大的“办公网”，这有几个好处：

1. 办公网的每一个用户可以自动漫游，无需修改配置而访问办公网的每一个节点
2. 办公、管理都走私网，貌似更显得专业、安全一些

# In detail
下面就以在CentOS6.*下为例来讲下怎样打洞（GRE tunnel），其他Linux发行版下的情况可以同理推之。

![Alt text](http://g.gravizo.com/g?
digraph G {
rankdir=LR

Netz101010029 [shape=none, label="10.10.10.0/29\ninternal", image="cloud.gif"]
Netz202020028 [shape=none, label="20.20.20.0/28\ndmz1", image="cloud.gif"]
Netz808080028 [shape=none, label="80.80.80.0/28\ndmz2", image="cloud.gif"]

Netz303030024 [shape=none, label="30.30.30.0/24\n", image="cloud_routed_net.gif"]
Netz404040024 [shape=none, label="40.40.40.0/24\n", image="cloud_routed_net.gif"]
Netz505050024 [shape=none, label="50.50.50.0/24\ndmz3", image="cloud_routed_net.gif"]
Netz606060024 [shape=none, label="60.60.60.0/24\n", image="cloud_routed_net.gif"]
Netz707070024 [shape=none, label="70.70.70.0/24\n", image="cloud_routed_net.gif"]

}
)