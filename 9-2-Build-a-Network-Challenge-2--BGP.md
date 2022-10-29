## Prerequisites:
On BTV-Router, set the default route 0.0.0.0 0.0.0.0 to 192.168.2.1 (ISP) 
```
enable
configure terminal
(config)# ip route 0.0.0.0 0.0.0.0 192.168.2.1
```

Use "default-information originate" in OSPF config to send default route to other routers in the area
```
enable
configure terminal
(config)# router ospf 1
(config-router)# default-information originate
```

Use "redistribute ospf 1" in BGP config to advertise all of the Foster 202 Co routes
```
enable
configure terminal
(config)# router bgp 3033
(config-router)# redistribute ospf 1
```
***
## BGP routing for ISPs, Partner, Customer and external Foster 202
* Define router instance: router bgp AS_Number_for_Router
* Identify peers 
* Advertise Networks within that AS

BTV Router
```
enable
configure terminal
(config)# router bgp 3033
(config-router) neighbor 192.168.2.1 remote-as 1010
```

Vermont ISP Router
```
enable
configure terminal
(config)# router bgp 1010
(config-router) neighbor 192.168.2.2 remote-as 3033
(config-router) neighbor 192.168.1.2 remote-as 2054
(config-router) network 192.168.1.0 mask 255.255.255.252
(config-router) network 192.168.2.0 mask 255.255.255.252
```

Pacific ISP Router
```
enable
configure terminal
(config)# router bgp 2054
(config-router) neighbor 192.168.1.1 remote-as 1010
(config-router) neighbor 192.168.3.2 remote-as 34908
(config-router) neighbor 192.168.4.2 remote-as 5132
(config-router) network 192.168.1.0 mask 255.255.255.252
(config-router) network 192.168.3.0 mask 255.255.255.252
(config-router) network 192.168.4.0 mask 255.255.255.252
```

Partner ISP Router
```
enable
configure terminal
(config)# router bgp 34908
(config-router) neighbor 192.168.3.1 remote-as 2054
(config-router) network 10.15.6.0 mask 255.255.255.0
(config-router) network 192.168.3.0 mask 255.255.255.252
```

Customer ISP Router
```
enable
configure terminal
(config)# router bgp 5132
(config-router) neighbor 192.168.4.1 remote-as 2054
(config-router) network 10.200.24.0 mask 255.255.255.0
(config-router) network 192.168.4.0 mask 255.255.255.252
```

