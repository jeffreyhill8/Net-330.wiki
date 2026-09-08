## Different Modes on a Cisco Switch/Router
Typing Enable or in short en in a switch or router switches your device from user mode into privileged execution mode. This grants you permissions to run much deeper diagnostic commands as well as enter global configuration mode in your device. 

Global configuration mode is entered through the command configure terminal or config t for short. When in configuration mode in your switch or router you can make permanent structural changes to the router itself. This is where full system changes will be completed. 

## Commands to Create a Vlan
>     en 
>     config t 
>     vlan 100
>     name FacStaff

## Commands to add a Vlan to a Specific Port
>     en 
>     config t
>     interface FastEthernet0/4
>     switchport access vlan 100

## Commands to Switch to Trunk Mode and Add Vlans
>     en
>     config t
>     interface FastEthernet0/1
>     switchport mode trunk
>     switchport trunk allowed vlan add 100

