* West Router
```
enable
hostname BenjiWestRouter
conf t
router ospf 1
network 10.25.1.32 0.0.0.3 area 0
network 10.25.40.0 0.0.0.255 area 0
```

* East Router
```
enable
hostname BenjiEastRouter
conf t
router ospf 1
network 10.25.1.20 0.0.0.3 area 0
network 10.25.20.0 0.0.0.255 area 0
```

* Data Center
```
enable
hostname BenjiDataCenter
conf t
router ospf 1
network 10.25.1.0 0.0.0.7 area 0
network 10.25.1.20 0.0.0.3 area 0
network 10.25.1.32 0.0.0.3 area 0
```

* Border Router
```
enable
hostname BenjiBorderRouter
conf t
router ospf 1
network 10.25.1.0 0.0.0.7 area 0
```

* OSPF On All Routers:
```
network 10.25.1.0 0.0.0.7 area 0
network 10.25.1.20 0.0.0.3 area 0
network 10.25.1.32 0.0.0.3 area 0
network 10.25.20.0 0.0.0.255 area 0
network 10.25.40.0 0.0.0.255 area 0
```