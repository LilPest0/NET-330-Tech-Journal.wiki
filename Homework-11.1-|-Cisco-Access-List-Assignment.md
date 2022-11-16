# Commands
### 2.  Block the 192.168.11.0/24 network from entering (inbound serial 0/0/0) on Router 3 using a Standard ACL
* Router 3
```
enable
conf t
ip access-list standard STND-1
deny 192.168.11.0 255.255.255.0
permit any
exit
interface serial 0/0/0
ip access-group STDN-1 in
exit
```

### 3. Block network 192.168.10.0/24 from reaching the Internet.
* Router 2
```
enable
conf t
ip access-list extended EXTEND-1
deny ip 192.168.10.0 0.0.0.255 host 200.200.200.1
permit ip any any
exit
interface serial 0/0/0
ip access-group EXTEND-1 out
exit
```

### 5. Complete 2  out of 3 Additional Configurations )listed as Bonus Tasks in .pka) using Extended Access Lists on the appropriate router
* FTP on R1
```
enable
conf t
ip access-list extended EXTEND-1
deny ip 200.200.200.0 0.0.0.255 host 192.168.20.200
permit ip any any
exit
interface serial 0/0/0
ip access-group EXTEND-2 in
exit
```

* Web Access
```
enable
conf t
ip access-list extended EXTEND-3
permit tcp any host 192.168.20.201 eq 80
deny udp any host 192.168.20.201
deny icmp any host 192.168.20.201
permit ip any any
exit
interface fastethernet 0/0
ip access-group EXTEND-3 out
exit
```