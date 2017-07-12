```
  之前在《西安实验室网络配置_20140916》中，给大家介绍了系统重启后，策略路由也不会丢失的配置方法，即，在系统启动文件/etc/rc.d/rc.local （RHEL）或 /etc/init.d/after.local （SuSE）中加入策略路由配置项。
         在最近一段时间的测试和网络使用过程中，发现这种配置方法在网卡故障重启后，或是网络服务重启后，还是会出现策略路由丢失的情况，从而引发FusionInsight集群工作状态异常。
         经过这两天走读网卡启动过程的相关系统脚本，找出了一个既能保证系统重启不丢，也能保证网卡重启不丢，网络服务重启也不丢的策略路由配置方法，请各位使用西安实验室双平面隔离环境的同学们参考配置，如下：
 
步骤1、在网口启动脚本的最后添加如下内容 （如果脚本的最后是exit语句，请把下面的语句插在exit之前）
SuSE的脚本路径：/etc/sysconfig/network/scripts/ifup-route
RHEL的脚本路径：/etc/sysconfig/network-scripts/ifup-routes
#************* add policy route   start 
ip rule show | grep -q 20096: >/dev/null
if [ $? -ne 0 ] ; then
    ip rule add from 96.0.0.0/8 pref 20096 table 96 
fi
ip rule show | grep -q 20097: >/dev/null
if [ $? -ne 0 ] ; then
    ip rule add from 97.0.0.0/8 pref 20097 table 97 
fi
ip rule show | grep -q 20098: >/dev/null
if [ $? -ne 0 ] ; then
    ip rule add from 98.0.0.0/8 pref 20098 table 98 
fi
ip route add default via 96.254.254.254 table 96 
ip route add default via 97.254.254.254 table 97 
ip route add default via 98.254.254.254 table 98 
#************* add policy route   end 
 
步骤2、重启网络服务，使策略路由生效(出现红色这些打印不用管，这是正常的)
SVR-28:/etc/sysconfig/network/scripts # service network restart 
Shutting down network interfaces:
RTNETLINK answers: File exists
RTNETLINK answers: File exists
RTNETLINK answers: No such process
    eth0      device: Broadcom Corporation NetXtreme BCM5719 Gigabi
RTNETLINK answers: File exists
RTNETLINK answers: File exists
RTNETLINK answers: No such process
```