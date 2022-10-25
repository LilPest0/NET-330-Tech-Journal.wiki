* West Router
```
#enable
#configure terminal
#(config)router ospf 1
#(config-router) network 10.25.1.32 0.0.0.3 area 0
#(config-router) network 10.25.40.0 0.0.0.255 area 0
```

* East Router
```
#enable
#configure terminal
#(config)router ospf 1
#(config-router) network 10.25.1.20 0.0.0.3 area 0
#(config-router) network 10.25.20.0 0.0.0.255 area 0
```

* Data Center
```
#enable
#configure terminal
#(config)router ospf 1
#(config-router) network 10.25.1.0 0.0.0.7 area 0
#(config-router) network 10.25.1.20 0.0.0.3 area 0
#(config-router) network 10.25.1.32 0.0.0.3 area 0
```

* Border Router
```
#enable
#configure terminal
#(config)router ospf 1
#(config-router) network 10.25.1.0 0.0.0.7 area 0
```

* OSPF On All Routers:
```
#(config-router) network 10.25.1.0 0.0.0.7 area 0
#(config-router) network 10.25.1.20 0.0.0.3 area 0
#(config-router) network 10.25.1.32 0.0.0.3 area 0
#(config-router) network 10.25.20.0 0.0.0.255 area 0
#(config-router) network 10.25.40.0 0.0.0.255 area 0
```