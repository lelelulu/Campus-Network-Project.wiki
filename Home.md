Welcome to the Campus-Network-Project wiki!

# 1.引言
## 1.1.项目介绍
根据大学校园设施设备情况，设计一个校园模拟网络.

## 1.2.项目要求
在学习了以下网络知识后：
* 企业网络基础配置，
* 学习OSI模型以及TCP/IP协议族组成原理，
* 网络中二层、三层中的各种协议, VTP/VLAN链路聚合lacp ,干道技术trunk
* 网关备份技术，生成树技术
* 设计简单网络结构拓扑并实现全网通信
* 运用NAT等技术实现小型网络接入互联网

将所学内容应用到校园网络模拟设计中


# 2.项目开发
## 2.1.项目开发平台介绍
Cisco Packet Tracer 是由Cisco公司发布的一个辅助学习工具，为学习思科网络课程的初学者去设计、配置、排除网络故障提供了网络模拟环境。用户可以在软件的图形用户界面上直接使用拖曳方法建立网络拓扑，并可提供数据包在网络中行进的详细处理过程，观察网络实时运行情况。可以学习IOS的配置、锻炼故障排查能力。

## 2.2.项目需求分析


## 2.3 项目重要技术介绍
热备份网关技术:
DMZ:
生成树技术:




## 2.4.项目基本思路
（1）先将所有的三层交换机的vtp配置好分别为2个server模式和7个client模式；
（2）配置所有干道(trunk)
（3）核心的三层交换机进行链路聚合lacp协议
（4）左边的核心三层交换机划分vlan8,9,10,右边的核心三层交换机划分vlan1,2,3,4,5
行政楼的vlan6,7,dmz的vlan11的划分
（5）使用pc模拟一个网段，并根据各自区域的划分，为相应二层交换机配置vlan
（6）在两个核心的三层交换机上配置属于行政楼和dmz区域的冗余网络，即vlan6,7,8
,vlan6,8的备用网关是右侧的三层交换机,vlan7的备用网关是左侧的三层交换机
（7）备用网关的生成树配置
（8）两个核心三层交换机的eigrp宣告,所有路由器的eigrp宣告,实现显示全网eigrp拓扑结构图
（9）nat的配置，完成外网对内网的访问



## 2.5.项目实现
 （1）配置所有的三层交换机的vtp，分别为2个server模式和7个client模式，配置命令如下：
 
      vtp domain XGD
      vtp mode client(server)
      vtp password cisco
      (vtp version 2)

（2）配置所有干道(trunk)
对于三层：

       switchport trunk encapsulation dotlq
对于二层：

       switchport  mode trunk

（3）核心的三层交换机进行链路聚合lacp协议
    
       channel-protocol lacp
       channel-group 12 mode active

（4）左边的核心三层交换机划分vlan8,9,10  右边的核心三层交换机划分vlan1,2,3,4,5，行政楼的vlan6,7  dmz的vlan11的划分
   
     如：int vlan 2
        ip add 10.1.1.254 255.255.255.0(网关+掩码)

（5）使用pc模拟一个网段，并根据各自区域的划分，为相应二层交换机配置vlan

        switchport mode access
        switchport access vlan 1

（6）热备份网关技术：在两个核心的三层交换机上配置属于行政楼和dmz区域的冗余网络，即vlan6,7,8;  vlan6,8的备用网关是右侧的三层交换机
vlan7的备用网关是左侧的三层交换机,配置步骤如下：
       
     int vlan 8
     ip add 10.4.1.252 255.255.255.0
     standby 1 ip 10.4.1.254
     standby 1 preempt//打开抢占方式决定行使权
     standby 1 priority 200//设置优先级
     standby 1 track f0/1  //上行链路监控

     备用网关配置如下：

     int vlan 8
     ip add 10.4.1.253 255.255.255.0
     standby 1 ip 10.4.1.254
     standby 1 preempt
     standby 1 priority 191
     standby 1 track f0/1

（7）生成树技术：

     spanning-tree mode pvst
     spanning-tree vlan 8 priority 0

     备用网关的生成树配置：

     spanning-tree mode pvst
     spanning-tree vlan 8 priority 4096（4096为次小）

（8）两个核心三层交换机的eigrp宣告，所有路由器的eigrp宣告,实现显示全网eigrp拓扑结构图
    
     router eigrp 100
     no auto-summary
     network 网段+反掩码

（9）nat的配置，完成外网对内网的访问

# 3.项目成果展示
项目截图：

 * 实现了热备份网关技术，提高行政楼和dmz网络的安全可靠性；
 * 每栋楼至少有一台交换机，从而达到减少线长，降低线路开销，节约人力费用的目的；
 * 使用NAT协议，控制外网访问权限，从而保障安全；
总之模块齐全，安全可靠，性价比高。

# 4.项目开发总结

