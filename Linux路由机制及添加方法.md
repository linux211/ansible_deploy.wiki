```
1.1      Linux路由机制及添加方法
在Linux 2.6中，系统默认会生成3个路由表：local，main，default。平时执行route命令看到的是main路由表中的内容，除了这3个默认路由表外，用户还可以根据需要添加自己的路由表，最多可达252张。通过合理配置和组合这些路由表，可以实现灵活而强大的路由功能。系统内的全部路由表信息，都记录在 /etc/iproute2/rt_tables 文件里：

ATCAX86_F0S8:/etc/iproute2 # cat rt_tables

#

# reserved values

#

255     local

254     main

253     default

0  unspec

#

# local

#

#1       inr.ruhep

ATCAX86_F0S8:/etc/iproute2 #

可以通过命令echo TABLE_ID TABLE_NAME >> /etc/iproute2/rt_tables为系统增加新的路由表，TABLE_ID可以是任意数字。

1.2      路由优先级
Linux中可以为路由指定优先级，范围是0-32767.系统自带的三张表中，default表的优先级最高，记录的是发往本地地址、广播地址的路由规则，由Linux内核自行维护，不允许用户进行修改；main表中内容通常较多，包含了没有特殊指定规则的所有路由；default表里存放的是“垫底”的默认路由，如果前面所有路由表都没有匹配成功，那么就按default表里指定的默认路由发送报文。可以通过命令ip rule查看路由rule：

ATCAX86_F0S8:/etc/iproute2 # ip rule

0: from all lookup local

32757: from 192.168.70.26 lookup 101

32758: from 192.168.71.26 lookup 103

32759: from 172.17.128.37 lookup 105

32760: from 172.16.128.37 lookup 104

32761: from 172.30.128.69 lookup 102

32762: from 172.19.128.64 lookup 4

32763: from 172.18.128.64 lookup 3

32764: from 172.17.128.64 lookup 2

32765: from 172.16.128.64 lookup 1

32766: from all lookup main

32767: from all lookup default

上述执行结果中，每一行的结构大致为：

[rule优先级]：from [源IP地址] lookup [路由表名称]

当IP报文向外发送，需要查找路由时，系统会依次匹配ip rule中配置的各条rule。值越小，优先级越高（为什么ip rule的最大个数比路由表的最大个数多得多？因为一个路由表可以被多个ip rule使用）。发包时最先查的永远是local表，最后查的是main和default表。用户可以在local和main之间插入自己想要的各种ip rule，并可以为这些ip rule加以限定：只对特定的源IP地址发出的报文有效。

1.3      ip rule命令
除了查询功能外，ip rule命令可实现的功能还有很多：

Usage: ip rule [ list | add | del | flush ] SELECTOR ACTION

SELECTOR := [ not ] [ from PREFIX ] [ to PREFIX ] [ tos TOS ] [ fwmark FWMARK[/MASK] ]

            [ dev STRING ] [ pref NUMBER ]

ACTION := [ table TABLE_ID ]

          [ prohibit | reject | unreachable ]

          [ realms [SRCREALM/]DSTREALM ]

          [ goto NUMBER ]

TABLE_ID := [ local | main | default | NUMBER ]

具体解释部分参数：

SELECTOR可以包括：

from PREFIX    可以实现基于源地址的匹配

to PREFIX      基于目的地址的匹配

tos TOS         匹配IP报文头中的TOS

dev STRING     匹配发报文的接口

pref NUMBER   add命令使用，指定rule的优先级

ACTION可以包括：

table TABLE_ID   SELECTOR的条件匹配成功后，按照TABLE_ID路由表查找路由

prohibit | reject | unreachable   SELECTOR条件匹配成功后，禁止该报文的发送（处理细节略有不同）

 

参数太多了，举几个例子：

ip rule add from 2.2.2.2 pref 32000 table 200

表示增加一条优先级为32000的ip rule，只对2.2.2.2发出的报文有效，这些报文需要查找200号路由表。

如果不输入pref参数，那么这条ip rule的优先级就会被设置为当前未被占用的最大值（例如，在前面的例子中，即为32760）。

ip rule add pref 32700 table 201

表示增加一条优先级为32700的ip rule，对所有报文有效，这些报文需要查找201号路由表。

ip rule add from 2.2.2.0/24 pref 20000 table 202

表示增加一条优先级为20000的ip rule，对2.2.2.0/24网段发出的报文有效，这些报文需要查找202号路由表。

ip rule add from 172.10.0.0/16 pref 1 unreachable

表示增加一条优先级为1的ip rule，对172.10.0.0/16网段发出的报文有效，这些报文将被丢弃，发送该报文的应用层将收到ICMP unreachable报文。

1.4      通过ip rule查看和设置路由表
进到某一个路由表之后，就不能再按照源IP地址选路了。因此，如果需要基于源IP地址使用不同的路由策略，就一定要在ip rule里加以区分。

ip route命令用于对单个路由表进行操作，也是个参数很多的命令：

Usage: ip route { ls | flush } SELECTOR

       ip route get ADDRESS [ from ADDRESS iif STRING ]

                            [ oif STRING ]  [ tos TOS ]

       ip route { add | del | change | append | replace | monitor } ROUTE

SELECTOR := [ root PREFIX ] [ match PREFIX ] [ exact PREFIX ]

            [ table TABLE_ID ] [ proto RTPROTO ]

            [ type TYPE ] [ scope SCOPE ]

ROUTE := NODE_SPEC [ INFO_SPEC ]

NODE_SPEC := [ TYPE ] PREFIX [ tos TOS ]

             [ table TABLE_ID ] [ proto RTPROTO ]

             [ scope SCOPE ] [ metric METRIC ]

INFO_SPEC := NH OPTIONS FLAGS [ nexthop NH ]...

NH := [ via ADDRESS ] [ dev STRING ] [ weight NUMBER ] NHFLAGS

OPTIONS := FLAGS [ mtu NUMBER ] [ advmss NUMBER ]

           [ rtt TIME ] [ rttvar TIME ] [ fragtimeout seconds ]

           [ window NUMBER] [ cwnd NUMBER ] [ initcwnd NUMBER ]

           [ ssthresh NUMBER ] [ reordering NUMBER ] [ realms REALM ]

           [ rto_min TIME ]

TYPE := [ unicast | local | broadcast | multicast | throw |

          unreachable | prohibit | blackhole | nat ]

TABLE_ID := [ local | main | default | all | NUMBER ]

SCOPE := [ host | link | global | NUMBER ]

FLAGS := [ equalize ]

MP_ALGO := { rr | drr | random | wrandom }

NHFLAGS := [ onlink | pervasive ]

RTPROTO := [ kernel | boot | static | NUMBER ]

TIME := NUMBER[s|ms|us|ns|j]

 

参数太多了，还是看几个例子。

ip route ls table 200

表示查看TABLE_ID为200的路由表信息；

ip route ls table local

表示查看系统的default路由表信息；

如果执行ip route不加任何参数，则等效于ip route ls table main，即表示查看系统的main路由表（ip rule中优先级32766的那张表）的信息。

查询结果示例：

Kernel IP routing table

Destination     Gateway         Genmask         Flags Metric Ref    Use Iface

70.100.2.0      *               255.255.255.0   U     0      0        0 eth0_1

70.103.1.0      *               255.255.255.0   U     0      0        0 bond9

70.103.2.0      *               255.255.255.0   U     0      0        0 eth1_2

70.103.2.0      *               255.255.255.0   U     0      0        0 eth1_1

70.103.2.0      *               255.255.255.0   U     0      0        0 bond8

loopback        *               255.0.0.0       U     0      0        0 lo

default         70.100.2.1      0.0.0.0         UG    0      0        0 eth0_1

 

显示结果格式很熟悉，和大多数网络设备都是一样的。各参数的含义：

Destination：目的网段或者目的IP地址

Gateway：下一跳IP地址，* 表示目的IP地址和自己同网段，不需要下一跳IP地址

Genmask：掩码

Flags：可以由多个标记组合而成，含义如下：

 U — 路由是活动的

 H — 目的IP地址是一个主机

 G — 目的IP地址是下一跳设备（常称为网关）

 R — 恢复动态路由产生的表项

 D — 由路由的后台程序动态生成

 M — 由路由的后台程序修改

 ! — 拒绝路由

Iface：该路由表项对应的报文发送接口。

其它参数不用关心。

继续举例：

ip route add unicast 192.168.0.0/24 via 192.168.100.5

表示在main路由表里增加一个网段路由，到192.168.0.0/24网段，下一跳地址为192.168.100.5。这里没有指定路由表ID，则默认增加到main路由表里。另外，这里的TYPE参数unicast是可以省略的；

ip route add default via 193.7.255.1

表示在main路由表里增加一个默认路由，下一跳地址为193.7.255.1。默认路由的含义是：在当前路由表里，如果所有路由规则都没有匹配成功，就按这条路由规则发送报文。因为没输入table参数，这个路由规则也是增加到了main路由表里；

ip route add default via 192.168.0.0 table 200

表示增加一个默认路由，增加到了200号路由表里。需要注意的是，每个路由表都可以有自己的默认路由，而且完全可以是互不相同的；

ip route add unreachable 172.16.82.184

表示在main路由表里增加一个禁止路由，到172.16.82.184这个地址的报文将被丢弃，应用层会收到一个ICMP reachable报文；

ip route add blackhole 192.168.0.0/16 table 201

表示在201号路由表里增加一个黑洞路由，到192.168.0.0/16这个网段的报文将被丢弃。和上一条命令的差异是，匹配到这条路由后被丢弃的报文是被“悄悄”丢弃的，应用层不会得到任何通知。

 

参考链接：http://3ms.huawei.com/hi/blog/82_74189.html

```