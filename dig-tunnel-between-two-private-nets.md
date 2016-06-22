# Summary
通过在两个私网之间打一条隧道（tunnel）而把他们连接起来的方法，在业界俗称“打洞”。这个恐怕对于大多数中小型企业来讲，都是绕不开的需求。为嘛大型公司没有这种需求呢？因为大公司有钱呀，可以买昂贵的网络设备来做这些事情，甚至于直接租用点对点专线来连接几个不同的私网。对啦，中小公司为嘛有那么多互相隔离的私网呢？这个简单，想想吧，互联网公司租用的IDC是不是有私网？（每个）办公室是不是有单独的私网？如果用了公有云，那么每个公有云是不是也有单独的私网？而把这些网络无缝的连接起来，组成一张大的“办公网”，这有几个好处：

1. 办公网的每一个用户可以自动漫游，无需修改配置而访问办公网的每一个节点
2. 办公、管理都走私网，貌似更显得专业、安全一些

# In detail
下面就以在CentOS6.*下为例来讲下怎样打洞（GRE tunnel），其他Linux发行版下的情况可以同理推之。

## 场景一
如下图所示：两个私网的网关都分别直接有公网地址。这个场景应该是最普遍的场景。
![场景一拓扑图](http://g.gravizo.com/g?
digraph G {
  rankdir="LR";
  GA [shape=box, label="GW_A"];
  NetA [label="NetA\\n10.0.0.0/24"];
  GA -> NetA [dir=none, taillabel=".1"];
  GA -> Internet [dir=none, taillabel="1.1.1.1"];
  Internet [label="internet"];
  Internet -> GB [dir=none, headlabel="2.2.2.2"];
  GB [shape=box, label="GW_B"];
  GB -> NetB [dir=none, taillabel=".1"];
  NetB [label="NetB\\n10.0.1.0/24"];
  GA -> GB [dir="none", style="dotted", label="GRE tunnel", headlabel="gw", taillabel="gw", constraint=false];
  {rank=same GA NetA}
  {rank=same GB NetB}
}
)

这个配置是最好写了，在GW_A上写配置文件/etc/sysconfig/network-scripts/ifcfg-gw
```
DEVICE=gw
ONBOOT=yes
TYPE=GRE
PEER_OUTER_IPADDR=2.2.2.2
PEER_INNER_IPADDR=10.0.1.0/24
MY_INNER_IPADDR=10.0.0.1
BOOTPROTO=none
```

同样的，在GW_B上写配置文件/etc/sysconfig/network-scripts/ifcfg-gw
```
DEVICE=gw
ONBOOT=yes
TYPE=GRE
PEER_OUTER_IPADDR=1.1.1.1
PEER_INNER_IPADDR=10.0.0.0/24
MY_INNER_IPADDR=10.0.1.1
BOOTPROTO=none
```

最后，分别在GW_A和GW_B上分别激活网络设备gw即可，具体命令是：
```Shell
ifup gw;
```

## 场景二
如下图所示：只有一个私网的网关（GW_B）直接有公网地址，另外一个(GW_A)没有直接接公网，但是它在Firewall_A设备上有个一对一的NAT(ip是1.1.1.1)，这个情况就稍稍复杂一些。

![场景二拓扑图](http://g.gravizo.com/g?
digraph G {
  newrank=true;
  rankdir=LR;
  compound=true;
  FWA [shape=box, label="Firewall A"];
  subgraph cluster_NetA {
    rankdir=LR;
    graph [style="dotted"];
    label="NetA\\n10.0.0.0/24";
    GA [shape=box, label="GW_A\\n.1"];
  }
  Internet [label="internet"];
  GB [shape=box, label="GW_B"];
  NetB [label="NetB\\n10.0.1.0/24"];
  FWA -> GA [dir="none", lhead="cluster_NetA", minlen=2];
  FWA -> Internet [dir=none, taillabel="1.1.1.1", minlen=2, labeldistance=2];
  GA -> Internet [dir=none, style="dashed", taillabel="1.1.1.1(NAT)", constraint=false, labeldistance=3];
  Internet -> GB [dir=none, headlabel="2.2.2.2", minlen=1.5, labeldistance=2];
  GB -> NetB [dir=none, taillabel=".1"];
  GA -> GB [dir="none", style="dotted", label="GRE tunnel", headlabel="gw", taillabel="gw", constraint=false, labeldistance=1];
  {rank=same GB NetB}
  {rank=same FWA GA}
}
)

在GW_A上写配置文件/etc/sysconfig/network-scripts/ifcfg-gw
```
DEVICE=gw
ONBOOT=yes
TYPE=GRE
PEER_OUTER_IPADDR=2.2.2.2
PEER_INNER_IPADDR=10.0.1.0/24
MY_INNER_IPADDR=10.0.0.1
BOOTPROTO=none
```

同样的，在GW_B上写配置文件/etc/sysconfig/network-scripts/ifcfg-gw
```
DEVICE=gw
ONBOOT=yes
TYPE=GRE
PEER_OUTER_IPADDR=1.1.1.1
PEER_INNER_IPADDR=10.0.0.0/24
MY_INNER_IPADDR=10.0.1.1
BOOTPROTO=none
```

最后，分别在GW_A和GW_B上分别激活网络设备gw即可，具体命令是：
```Shell
ifup gw;
```

细心的人会发现，这两种场景下配置文件是一样的！对，就是一样的。:)

## 场景三
如下图所示：两个私网的网关（GW_A和GW_B）都没有公网地址，都是通过防火墙设备(Firewall_A和Firewall_B)上分别做的一对一的NAT(ip分别是1.1.1.1和2.2.2.2)。

![场景三拓扑图](http://g.gravizo.com/g?
digraph G {
  newrank=true;
  rankdir=LR;
  compound=true;
  FWA [shape=box, label="Firewall A"];
  subgraph cluster_NetA {
    rankdir=LR;
    graph [style="dotted"];
    label="NetA\\n10.0.0.0/24";
    GA [shape=box, label="GW_A\\n.1"];
  }
  Internet [label="internet"];
  FWB [shape=box, label="Firewall B"];
  subgraph cluster_NetB {
    rankdir=LR;
    graph [style="dotted"];
    label="NetB\\n10.0.1.0/24";
    GB [shape=box, label="GW_B\\n.1"];
  }
  FWA -> Internet [dir=none, taillabel="1.1.1.1", minlen=2, labeldistance=2];
  Internet -> FWB [dir="none", headlabel="2.2.2.2", minlen=2, labeldistance=2];
  FWA -> GA [dir="none", lhead="cluster_NetA", minlen=2];
  FWB -> GB [dir="none", lhead="cluster_NetB", minlen=2];
  GA -> Internet [dir=none, style="dashed", taillabel="1.1.1.1(NAT)", constraint=false, labeldistance=3];
  Internet -> GB [dir=none, style="dashed", headlabel="2.2.2.2(NAT)", minlen=1.5, labeldistance=2];
  GA -> GB [dir="none", style="dotted", label="GRE tunnel", headlabel="gw", taillabel="gw", constraint=false, labeldistance=1];
  {rank=same FWB GB}
  {rank=same FWA GA}
}
)

这种场景下，其实GW_A和GW_B上的配置跟前两种场景其实也应该是一样的。：）

# 优点

这样配置的好处是显而易见的：

1. 避免引入虚接口gw上的端对端地址（反之如果引入虚接口的端对端地址会带来多少的事儿做过的人都知道）
2. 这样配置非常清晰，可以单独起、停虚接口
