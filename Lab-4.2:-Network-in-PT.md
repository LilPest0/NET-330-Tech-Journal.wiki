# Design 
## 1. Plan IP Scheme:
* You will use 10.X.0.0/8 where X is a random number

* Create a table for your IP subnets that includes

* Network Address, Subnet Mask, VLAN ID, Host Ranges, Default Gateway (Router) and DHCP pool ranges

* You need to include the following subnets:

  - Default Subnet (VLAN 1) used for networking services such as DHCP and DNS (150 IP's)

  - "Clinic" VLAN used for Dr.'s and Nurses (300 IP's)

  - "Visitor" VLAN used by patients and guests (300 IP's)

  - "Office" VLAN used for administrative staff (300 IP's)

  - "Counseling" VLAN used by mental health practice (150 IPs)
![image](https://user-images.githubusercontent.com/90120192/192827440-2e13f770-0eda-4229-9b12-f1c3a67af1a5.png)
## 2. Design the network in Packet Tracer:
* Create Border/Distribution, Core, and Edge boundaries
  - Draw lines in PT
* Use 2960 switches
* Use 3560 Multilayer switch as router
![image](https://user-images.githubusercontent.com/90120192/192827972-a2b492a2-5cd4-43bf-9d2d-0152128921a8.png)
***
# Build
## 1. Configure Hospital Router
Enable routing & add each vlan to database
```
# config t
# enable 
# ip routing 
# int vlan xx (number changes each time)
# ip address 10.16.x.1 255.255.255.0 (IP and subnet changes each time)
# no shutdown
```
* Trunk ports to core switches
## 2. Configure North-Core Switch (can copy to South Later)
* Add VLANS
* Configure trunk ports to connect the Core Switch to router and Core Switch to edge switch
![image](https://user-images.githubusercontent.com/90120192/192829043-edf13cf0-32c2-4e06-a4b6-6bd76dddf662.png)
## 3. Configure North Wing Edge Switch (can copy to South later)
* Assign 6 ports to Clinic
* Assign 4 ports to Visitor
* Assign 6 ports to Office
* Configure 1 trunk port to connect core switch
  - Configured each of the above ports to be access, then made a new pc to connect to each of the subnets on one of their respective ports.
## 4. Configure Data-Center-Core switch
* Only uses VLAN 1 (so minimal config required)
* Connect Data-Center-Core to Router (Trunk not required on either side)
## 5. Configure DHCP Server
![image](https://user-images.githubusercontent.com/90120192/192830132-d3f54c8a-3153-4801-a7ba-a26bf49189f6.png)
Assign helper IPs:
* in border router cli,
```
# interface vlan xx (changes each set up)
# ip helper-address 10.25.0.2 (DOES NOT CHANGE)
```
## 6. Config clients in North Wing Edge
* You should now have DHCP working so it should be easy

* Make sure connecting to the correct ports for the VLAN

* SCREENSHOT: North PC pinging South PC
![image](https://user-images.githubusercontent.com/90120192/192830607-ea383ff2-cae3-4d9c-82da-26836310a38a.png)
## 7. Config DNS
* Give the DNS server appropriate ip
* Add A-records
* Connect to data-center-core
* Enable DNS
![image](https://user-images.githubusercontent.com/90120192/192830943-896a3080-7838-4f28-a36e-b6f401c37959.png)

