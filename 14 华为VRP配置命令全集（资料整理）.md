# 14 华为VRP配置命令全集（资料整理）

# 华为 VRP 常用配置命令全集（资料整理版）

> **来源**：知乎《别再到处找！华为路由器全套配置命令（网工必备）》https://zhuanlan.zhihu.com/p/2108184859344754570
> **整理日期**：2026-12-21
> **说明**：按原文 11 大类完整提取。原文个别命令有笔误，已在本版中用「⚠️ 校对」标注正确写法，建议以本版为准。
> **用途**：机房调试、eNSP 实验、项目交付、考证备考的随身速查手册。

---

## 一、系统管理类

### 1. 查看系统信息

```
display version                     # 查看设备版本、VRP版本
display current-configuration       # 查看设备当前运行配置
display saved-configuration         # 查看Flash中保存的启动配置
display device                      # 查看硬件状态、CPU、内存、模块信息
display clock                       # 查看系统当前时间
display license                     # 查看设备许可授权信息
display environment                 # 查看设备温度、风扇电源状态
```

### 2. 设备基础管理

```
sysname <R1>                            # 修改设备主机名
save                                    # 保存当前配置到Flash
reboot                                  # 重启设备
reboot fast                             # 快速重启，跳过部分自检
delete <文件名>                         # 删除Flash中的文件
reset saved-configuration               # 清空已保存的启动配置，重启生效
set factory-configuration from default  # 恢复出厂配置
undo info-center enable                 # 关闭日志输出（防止刷屏）
```

### 3. 用户、权限与登录

```
local-user admin password irreversible-cipher Admin@2025  # 创建本地加密用户
local-user admin service-type terminal ssh telnet         # 设置用户支持的登录方式
local-user admin privilege level 15                       # 设置用户权限等级0-15
local-user admin idle-timeout 10                          # 设置用户超时断开时间
super password cipher Super@123                           # 设置切换高等级特权密码

user-interface vty 0 4                         # 进入0-4共5个虚拟终端线路
authentication-mode password                   # VTY使用密码认证
set authentication password cipher Tel@123     # 设置VTY登录密码
authentication-mode aaa                        # VTY采用AAA本地用户认证
idle-timeout 5 0                               # VTY空闲超时5分钟
```

---

## 二、接口配置类

### 1. 物理接口基础

```
interface GigabitEthernet 0/0/1       # 进入千兆接口视图
ip address 192.168.1.1 255.255.255.0  # 配置IP与掩码
undo shutdown                         # 开启接口
shutdown                              # 关闭接口
description Link-To-R2                # 添加接口描述
duplex full                           # 设置全双工
speed 1000                            # 设置接口速率

display interface GigabitEthernet 0/0/1    # 查看接口详细状态、流量、错误统计
display ip interface brief                 # 简要查看所有接口IP、物理协议状态
display this                               # 查看当前视图下生效配置
```

### 2. 子接口（单臂路由）

```
interface GigabitEthernet 0/0/1.10     # 创建子接口，.10对应VLAN10
dot1q termination vid 10               # 子接口封装802.1Q，关联VLAN10
arp broadcast enable                   # 开启子接口ARP广播（单臂路由必配）
ip address 192.168.10.1 255.255.255.0
```

> ⚠️ 校对：`arp broadcast enable` 是单臂路由最容易漏配的一条，漏了 PC 无法通信。

### 3. 串口与链路层协议

```
interface Serial 0/0/0                 # 进入串口接口
link-protocol ppp                      # 接口封装PPP协议
ppp authentication-mode chap           # 本端配置CHAP认证（验证对端）
ppp chap user R1                       # CHAP认证用户名
ppp chap password cipher Chap@123      # CHAP认证密码
link-protocol hdlc                     # 封装HDLC协议（华为串口默认）
```

---

## 三、VLAN 相关

```
vlan 10                               # 创建VLAN10
port GigabitEthernet 0/0/2            # 将接口加入VLAN（交换板卡）
port link-type trunk                  # 设置接口为Trunk模式
port trunk allow-pass vlan 10 20      # Trunk放行指定VLAN

display vlan                          # 查看VLAN信息
display port vlan                     # 查看接口VLAN归属
```

---

## 四、路由协议类

### 1. 静态路由、默认路由

```
ip route-static 10.0.0.0 255.255.255.0 192.168.1.2   # 静态路由，下一跳地址
ip route-static 0.0.0.0 0.0.0.0 192.168.1.2          # 默认路由
ip route-static 172.16.0.0 16 GigabitEthernet0/0/1   # 出接口方式静态路由

display ip routing-table                  # 查看全局路由表
display ip routing-table protocol static  # 只查看静态路由
```

> ⚠️ 校对：华为 VRP 的掩码必须写点分十进制，第三行正确写法为：
> `ip route-static 172.16.0.0 255.255.0.0 GigabitEthernet0/0/1`

### 2. RIP 动态路由

```
rip 1                                  # 启动RIP进程1
version 2                              # 使用RIPv2版本
undo summary                           # RIPv2关闭自动汇总
network 192.168.1.0                    # 宣告直连主类网段

display rip 1                          # 查看RIP进程信息
display ip routing-table protocol rip  # 查看RIP学习路由
```

### 3. OSPF 动态路由

```
ospf 1 router-id 1.1.1.1               # 启动OSPF进程，手动指定Router-ID
area 0                                 # 进入骨干区域Area 0
network 192.168.1.0 0.0.0.255          # 宣告网段，使用反掩码

ospf cost 10                            # 接口视图下修改OSPF开销cost
display ospf peer brief                 # 查看OSPF邻居简要
display ospf lsdb                       # 查看OSPF链路状态数据库LSDB
display ip routing-table protocol ospf  # 查看OSPF路由
```

---

## 五、安全 ACL 访问控制

```
acl 2000                                  # 创建基本ACL 2000（源IP过滤）
rule permit source 192.168.1.0 0.0.0.255  # 允许该网段流量
rule deny source any                      # 拒绝其余所有
acl 3000                                  # 创建高级ACL3000，可匹配源目IP、端口
rule deny tcp source 192.168.2.0 0.0.0.255 destination-port eq 80
rule permit ip

interface GigabitEthernet0/0/1
traffic-filter inbound acl 2000        # 接口入方向调用ACL
traffic-filter outbound acl 3000       # 接口出方向调用ACL
display acl 2000                       # 查看ACL配置与命中计数
display traffic-filter interface GigabitEthernet 0/0/1 # 查看接口ACL应用
```

---

## 六、NAT 地址转换

```
nat address-group 1 202.100.1.10 202.100.1.20   # 创建NAT地址池1
nat outbound 2000 address-group 1 no-pat        # 多对多NAT，no-pat不做端口复用
nat outbound 2000                               # Easy-IP，直接使用出接口公网IP做PAT
nat server protocol tcp global 202.100.1.3 80 inside 192.168.1.10 80  # NAT服务器，端口映射

display nat all                      # 查看全部NAT信息
display nat session table            # 查看NAT会话表
```

---

## 七、DHCP 服务配置

```
dhcp enable                           # 全局开启DHCP功能
interface GigabitEthernet0/0/1
dhcp select interface                 # 接口模式DHCP，基于接口地址分配
dhcp server dns-list 8.8.8.8 114.114.114.114  # 下发DNS地址
dhcp server lease day 3               # 设置地址租期3天
dhcp server excluded-ip-address 192.168.1.1 192.168.1.10 # 排除不分配的IP段

# 全局地址池模式
dhcp pool POOL1
network 192.168.20.0 mask 255.255.255.0
gateway-list 192.168.20.1
dns-list 8.8.8.8
lease day 1

display dhcp server pool              # 查看DHCP地址池
display dhcp server lease             # 查看已分配地址租约
```

> ⚠️ 校对：华为 VRP 创建全局地址池的正确命令是 `ip pool POOL1`（不是 `dhcp pool POOL1`）。

---

## 八、STP 生成树

```
stp enable                            # 全局开启STP
stp mode stp                          # 设置模式STP，也支持rstp/mstp
stp root primary                      # 设置本设备为根桥
stp root secondary                    # 设置为备份根桥
interface GigabitEthernet0/0/2
stp disable                           # 接口关闭STP（接终端PC）
stp edged-port enable                 # 配置边缘端口（终端接入端口）

display stp brief                     # 查看生成树简要状态
```

---

## 九、时间与日志调试

```
clock datetime 10:00:00 2025-04-27    # 手动设置系统时间
clock timezone GMT+8 add 08:00        # 设置时区东八区

info-center enable                    # 开启信息中心日志
info-center console debugging         # 日志输出到控制台
info-center monitor debugging         # 日志输出到VTY远程终端
info-center logfile level informational # 设置日志文件级别

debugging ip icmp                     # 开启ICMP调试（按需，不要all）
undo debugging all                    # 关闭全部调试输出
display logbuffer                     # 查看设备本地日志缓存
```

---

## 十、网络诊断维护

```
ping 192.168.1.1                      # ping连通性测试
ping-a 192.168.1.1 10.0.0.1           # 指定源IP ping测试
tracert 10.0.0.1                      # 路由路径追踪
display arp                           # 查看ARP表项
display mac-address                   # 查看MAC地址表
display fib                           # 查看FIB转发信息库
display ip statistics                 # IP报文统计
display cpu-usage                     # 查看CPU使用率
display memory-usage                  # 查看内存占用
```

> ⚠️ 校对：`ping-a` 中间应有空格，正确写法为 `ping -a 192.168.1.1 10.0.0.1`。

---

## 十一、基础 SSH 远程登录

```
stelnet server enable                 # 开启SSH服务
rsa local-key-pair create             # 生成本地RSA密钥对
user-interface vty 0 4
authentication-mode aaa
protocol inbound ssh                  # VTY仅允许SSH接入

display ssh server status             # 查看SSH服务状态
```

---

## 与本手册已有内容的对照

| 资料章节 | 学习库对应文档 |
| --- | --- |
| 系统管理/接口/SSH | 11《网络安全与接入控制详解》（管理面安全） |
| VLAN/子接口/STP | 07《二层交换技术详解》 |
| 静态路由/RIP/OSPF | 08《路由技术与 OSPF 详解》 |
| ACL/NAT | 09《ACL 与 NAT 技术详解》 |
| DHCP | 05《TCP/IP 协议族详解》第 5 节 |
| 网络诊断维护 | 02《网络规划设计、安全与故障排查》第 5 节 |
| 全套命令速查 | 03《面试高频考点与命令速查》第 3 节 + 本册附录 |

> 原文结语提醒：网络方案千变万化，命令只是基础，实际部署一定要结合拓扑规划、安全策略和业务需求调整；上线前做好备份、连通性测试与日志检查。
