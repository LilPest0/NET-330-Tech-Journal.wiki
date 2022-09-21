### How to create pools
* On the DHCP-01 server, navigate to the Services tab and go to DHCP
* Enable DHCP by clicking the "on" button
* Create pools for each user subnet, using appropriate addresses and subnet masks

### Working with serverPool
* Default gateway = router address for given VLAN
* Leave DNS at `0.0.0.0`
* Start IP address -the first IP that you want to assign (I suggest starting at 20, 50, or 100)
* Subnet mask for VLAN
* Leave TFTP at `0.0.0.0`

### Assigning IP Helper Addresses
* Navigate to CLI on east-core-switch
```
enable
config t
interface vlan XXX
ip helper-address 10.34.100.2
```
* Repeat commands for each VLAN (XXX)

### Any issues you encountered
* Assigning helper ip addresses had some initial difficulty, but I figured it out pretty easily
* Once I finished the network, nothing could ping outside its subnet for some reason. It may have has something to do with a potential mistake in the setup