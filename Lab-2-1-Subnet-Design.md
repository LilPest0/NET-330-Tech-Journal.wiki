## Cisco Router & Switch Mode Commands:
You can tell what mode you're in by looking at the prompt for your input in the CLI.
* EXEC (execute) mode uses a `>` flag. This is the typical user operation mode.
* Privileged EXEC mode is the advanced operation mode of Cisco IOS. It uses a `#` tag in the prompt.
* Use `conf d` to enter config commands in global configuration mode. The prompt is `(config)#`
* Mode 1 in the CLI is User Management Mode, used for getting info about device. In this state, the router cannot be used. Use the `enable` command to switch from this mode to the next and enable the router.
* Switch from up mode to down mode with `disable`
## Commands to Make VLANs on Switches
* To create a new vlan, run `vlan 10`
* After creating the vlan, immediately name it by doing `name (insertnamehere)`
Configure the switch port to be an access point for the VLAN
* `switchport mode access`
* `switchport access vlan 10`
***
## Setting access and trunk ports on switch
* Create a trunk port by executing `switchport mode trunk`
***
## Configure interfaces in "ranges"
`Switch(config)#interface range <range>`
Options:
* `< _ >` Allows for a continuous range to be specified such as interface range fa0/1-24
* `<,>` Allows for a specific interface to be selected suck as interface range fa0/3, fa0/10






