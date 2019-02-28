# VRF-Notes
Some information about vrf for my study

[VRF Configuration]
The following example shows two VRF devices configured on top of the switch ports:

            +------------------------+                   +------------------------+
            |  vrf-blue (table 10)   |                   |   vrf-red (table 20)   |
            +------------------------+                   +------------------------+
               |                  |                         |                  |
           +-------+          +-------+                 +-------+          +-------+
           | sw1p3 |          | sw1p5 |                 | sw1p4 |          | sw1p6 |
           +-------+          +-------+                 +-------+          +-------+
         192.168.100.1/24   192.168.101.1/24          192.168.100.1/24   192.168.200.1/24

To create the VRF devices on switch 5812-3.1 version, run:
## Initial
root@Xorplus:/cftmp#  ip link show
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN mode DEFAULT group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
2: dummy0: <BROADCAST,NOARP> mtu 1500 qdisc noop state DOWN mode DEFAULT group default qlen 1000
    link/ether 5a:e2:d8:15:6e:c5 brd ff:ff:ff:ff:ff:ff
3: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP mode DEFAULT group default qlen 1000
    link/ether cc:37:ab:be:0e:d0 brd ff:ff:ff:ff:ff:ff
4: tunl0@NONE: <NOARP> mtu 1480 qdisc noop state DOWN mode DEFAULT group default qlen 1000
    link/ipip 0.0.0.0 brd 0.0.0.0
5: sit0@NONE: <NOARP> mtu 1480 qdisc noop state DOWN mode DEFAULT group default qlen 1000
    link/sit 0.0.0.0 brd 0.0.0.0
6: vlan.1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UNKNOWN mode DEFAULT group default qlen 1000
    link/ether cc:37:ab:be:0e:d1 brd ff:ff:ff:ff:ff:ff
## Setup:
### 1、root@Xorplus:/cftmp# ip link add name vrf-blue type vrf table 10
7: vrf-blue: <NOARP,MASTER> mtu 65536 qdisc noop state DOWN mode DEFAULT group default qlen 1000
    link/ether 86:b0:dd:f5:91:b7 brd ff:ff:ff:ff:ff:ff
### root@Xorplus:/cftmp# ip link set dev vrf-blue up
7: vrf-blue: <NOARP,MASTER,UP,LOWER_UP> mtu 65536 qdisc noqueue state UP mode DEFAULT group default qlen 1000
    link/ether 86:b0:dd:f5:91:b7 brd ff:ff:ff:ff:ff:ff
### root@Xorplus:/cftmp# ip -V link show type vrf  
ip utility, iproute2-ss171113
###2、Set a default route in each table to prevent lookup from leaking into other tables:
root@Xorplus:/cftmp#  ip -6 route add table 10 unreachable default  
Note: This is mainly important for packets forwarded by the kernel. The device, upon route miss will drop the packet.
## Then, enslave the ports to these devices like you would any other master device (e.g. bridge, bond):
$ ip link set dev sw1p3 master vrf-blue
$ ip link set dev sw1p5 master vrf-blue
$ ip link set dev sw1p4 master vrf-red
$ ip link set dev sw1p6 master vrf-red





























