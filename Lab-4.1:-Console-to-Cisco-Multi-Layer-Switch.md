## Console access to Cisco MLS
We began by plugging the switch into the USB Port on Micah's computer with a serial cable
* Open Device Manager to find the COM port being used. 
    - We had a bit of trouble finding the COM port at first, but we switched out our cable and then we found it. The issue was a faulty serial cable.
* Power on the switch
* Open PuTTY on computer
* Connection > Serial
    - Serial Line to Connect: COM port
    - Bps: 9600
    - Data bits: 8
    - Stop bits: 1
    - Parity and flow control: none

## Clear configuration from Cisco Catalyst
* If prompted to run setup wizard, deny
```
enable
write erase
yes
reload
no
```
Confirm that you want to reload the switch and say no if prompted to run Setup Wizard
![image](https://user-images.githubusercontent.com/90120192/192163338-d251afe6-06d6-4a98-b763-1d644b368a19.png)
