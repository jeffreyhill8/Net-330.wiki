# Lab 6.1 Static NAT 

## Configuring Inside and Outside on Nat Interfaces 

>     interface (Whichever Interface you want define eg. fastEthener 0/0) 
>     ip nat inside 
>     exit

>     interface (Whichever Interface you want define eg. fastEthener 0/1) 
>     ip nat outside
>     exit

## Creating the Static Rule 

>     ip nat inside source static (Inside Local Address eg. 10.0.0.2) (Inside Global address, what the world will see eg. 50.0.0.1)

## Lab 6.1 Example of Above Commands

>     R1(config)#interface fastEthernet 0/0
>     R1(config-if)#ip nat inside
>     R1(config-if)#exit
>     R1(config)#interface serial 0/0/0
>     R1(config-if)#ip nat outside
>     R1(config-if)#exit

>     R1(config)#ip nat inside source static 10.0.0.2 50.0.0.1

# Lab 6.2 NAT Configuration - PAT 

## Configuring Inside and Outside on Nat Interfaces 

>     interface (Whichever Interface you want define eg. fastEthener 0/0) 
>     ip nat inside 
>     exit

>     interface (Whichever Interface you want define eg. fastEthener 0/1) 
>     ip nat outside
>     exit

## Create Address Pool 

>     ip nat pool (Pool Name) (First Public IP available for Translation) (Last Public IP) netmask (Subnet Mask for Public Network) 

## Create an access list of internal IPs allowed to use the pool 

>     Access-list (Access-List Number eg. 1) permit (IP LAN that needs Internet Access) (Inverse of LANs subnet mask eg. 0.0.0.255 for /24)

## Tie access list and pool together with overload 

>     ip nat sourse list (Same Access-List number you used when creating access list) pool (Pool Name) overload

## Lab 6.2 Example of Above Commands

>     R1(config)#interface fastEthernet 0/0
>     R1(config-if)#ip nat inside
>     R1(config-if)#exit
>     R1(config)#interface serial 0/0/0
>     R1(config-if)#ip nat outside
>     R1(config-if)#exit

>     R1(config)#ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0

>     R1(config)#access-list 1 permit 192.168.0.0 0.0.0.255

>     R1(config)#ip nat inside source list 1 pool test overload

## To Verify 

>     show ip nat translations (In enable Mode not configuration) 