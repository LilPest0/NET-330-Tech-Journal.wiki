# Configure interfaces
### 1. Assign appropriate IP addresses to all router interfaces and the servers, make sure to make a note of the addresses as you will need to keep track of them

### 2. Assign default routes on Champlain and Middlebury Routers to point to VTEL
* Champlain ROuter:
```
enable
conf t
ip route 0.0.0.0 0.0.0.0 216.93.144.1
```

* Middlebury Router:
```
enable
conf t
ip route 0.0.0.0 0.0.0.0 140.230.18.1
```

### 3. You should be able to ping from Champlain router to Middlebury router on Public ip's. Do not proceed until public ping is successful. Champlain to Middlebury private ip's should not be able to ping
* Champlain router:
```
ping 140.230.18.1
```

# Configure Champlain and Middlebury Router
### 1. Identify traffic to send through tunnel with access-list
From config mode, an access-list is needed to identify traffic that needs to be sent through the tunnel
* Champlain: 
```
access-list 101 permit ip 172.16.84.0 0.0.0.255 192.168.25.0 0.0.0.255
```
* Middlebury:
```
access-list 102 permit ip 192.168.25.0 0.0.0.255 172.16.84.0 0.0.0.255 
```

### 2. Configure IKE Phase 1 ISAKMP Policy on Champlain Router
Remember - ipsec site-to-site VPN's require parameters for 2 tunnels.  This first one is to set up for a secure key exchange - so that session keys can be securely set-up for the bulk data transfer in the second tunnel.

You will configure the crypto ISAKMP policy idenitified with the number "10" and the shared authentication key "NET330" . You will configure the encryption method, key exchange method, and DH method. Note: The highest DH group currently supported by Packet Tracer is group 5. In a production network, you would configure at least DH 14.

* Champlain:
```
R1(config)# crypto isakmp policy 10
R1(config-isakmp)# encryption aes 256
R1(config-isakmp)# authentication pre-share
R1(config-isakmp)# group 5
R1(config-isakmp)# exit
R1(config)# crypto isakmp key NET330 address 140.230.18.2
```

* Middlebury
```
R2(config)# crypto isakmp policy 10
R2(config-isakmp)# encryption aes 256
R2(config-isakmp)# authentication pre-share
R2(config-isakmp)# group 5
R2(config-isakmp)# exit
R2(config)# crypto isakmp key NET330 address 216.93.144.2
```

### 3. Configure the IKE Phase 2 IPsec policy
This sets the parameters for the internal tunnel - the one that will transfer data between the two sites
* Champlain and Middlebury Routers:
```
enable
configure terminal
crypto ipsec transform-set VPN-SET esp-aes esp-sha-hmac
```
* CHamplain:
```
crypto map VPN-MAP 10 ipsec-isakmp
description VPN connection to Middlebury
set peer 140.230.18.2
set transform-set VPN-SET
match address 101
exit
```

* Middlebury:
```
crypto map VPN-MAP 10 ipsec-isakmp
description VPN connection to Champlain
set peer 216.93.144.2
set transform-set VPN-SET
match address 102
exit
```

### 4. Configure the "crypto map" on the outgoing interface.
You can bind the "VPN-MAP" crypto map you created  to the outgoing  interface (likely FastEthernet 0/0 in our lab)
* Champlain and Middlebury:
```
enable
configure terminal
interface FastEthernet 0/0
crypto map VPN-MAP
```
The VPN should be done now

# Verification
Exit config mode and use the command "show crypto ipsec sa" to view whether the SA (security associations) are set up correctly in both directions.

Ping between the Champlain Server and Middlebury Server in both directions to generate some traffic. If VPN is set up correctly, it will work!

* `show crypto ipsec sa` should now show some encrypted packets in the stats.

### SUBMIT: Screenshots showing the full output of "show crypto ipsec sa" from both the Champlain and Middlebury Router showing that packets were encrypted/decrypted

