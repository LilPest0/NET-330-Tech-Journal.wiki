# BTV-Router
### Network
* Fa0/0 172.16.10.1 255.255.255.0
* Se0/1/0 172.16.0.1 255.255.255.252
### OSPF
* router ospf 1
* network 172.16.0.0 0.0.0.3 area 0
* network 172.16.10.0 0.0.0.255 area 0
# MTL-Router
### Network
* Fa0/0: 172.16.20.1 255.255.255.0
* Se0/1/0: 172.16.0.2 255.255.255.252
### OSPF
* router ospf 1
* network 172.16.20.0 0.0.0.255 area 0
* network 172.16.0.0 0.0.0.3 area 0
# BTV-DMS
### VLAN
* interface vlan 10
* ip address 172.16.10.2 255.255.255.0
* interface vlan 6
* ip address 172.16.6.1 255.255.255.0
* interface vlan 5
* ip address 172.16.5.1 255.255.255.0
* interface fa0/1
* vlan 10
* interface fa0/2
* vlan 5
* interface fa0/6
* vlan 6
### OSPF
* ip routing
* router ospf 1
* network 172.16.10.0 0.0.0.255 area 0
* network 172.16.5.0 0.0.0.255 area 0
* network 172.16.6.0 0.0.0.255 area 0