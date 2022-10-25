# OSPF Authentication Assignment
## 1. Research OSPF authentication and submit the following: 
### A paragraph in your own words on potential security issues related to OSPF if authentication is not used
* Neglecting authentication in OSPF can lead to attacks such as unauthorized OSPF routing messages being injected into a network, sometimes without detection. This can lead to routing tables being damaged. Another issue that can happen is false routing information being injected, leading to DoS attacks.

### A paragraph in your own words on how OSPF authentication works and the most common methods 
* A common method is configuring OSPF so that every OSPF message is authenticated, preventing attacks from rouge routers. This can be done through clear text authentication, which uses clear text passwords, and MD5 authentication, which secures the password by encrypting it so it isn’t in cleartext on the network.

***
## 2. Configuring OSPF authentication:  Using the Packet Tracer Network from the OSPF Class Activity Lab:

### Document in writing and submit the configuration required to set-up OSPF Authentication on Routers 1 through 4. List the specific configuration lines for each router.
* West Router:
```
#enable
#configure terminal
#(config) interface g0/0
#(config-if) ip ospf message-digest-key 1 md5 password
#(config-if) exit
#(config) interface g0/1
#(config-if) ip ospf message-digest-key 1 md5 password
#(config-if) router ospf 1
#(config-router) area 0 authentication message-digest
```

* East Router:
```
#enable
#configure terminal
#(config) interface g0/0
#(config-if) ip ospf message-digest-key 1 md5 password
#(config-if) exit
#(config) interface g0/1
#(config-if) ip ospf message-digest-key 1 md5 password
#(config-if) router ospf 1
#(config-router) area 0 authentication message-digest
```

* Data Center:
```
#enable
#configure terminal
#(config) interface g0/0
#(config-if) ip ospf message-digest-key 1 md5 password
#(config-if) exit
#(config) interface g0/1
#(config-if) ip ospf message-digest-key 1 md5 password
#(config-if) exit
#(config) interface g0/2
#(config-if) ip ospf message-digest-key 1 md5 password
#(config-if) router ospf 1
#(config-router) area 0 authentication message-digest
```

* Border:
```
#enable
#configure terminal
#(config) interface g0/0
#(config-if) ip ospf message-digest-key 1 md5 password
#(config-if) router ospf 1
#(config-router) area 0 authentication message-digest
```

### Configure OSPF Authentication in the Packet Tracer file from the class lab. Submit the Packet Tracer file with OSPF Authentication in effect.
