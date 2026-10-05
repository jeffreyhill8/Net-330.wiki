## Why do we need DHCP Pools 

A DHCP pool is basically a template the DHCP server uses to decide what settings to give a client. Without a pool matching a client's subnet, the server has nothing to hand out.The pool tells the server:

- Which range of addresses to give out (the start IP and max users)
- Which subnet mask to use (/24 for Counseling, /23 for the others)
- Which default gateway to give the client, which is the router's SVI for that VLAN
- Which DNS server to point it to

## How to create server pools

>     Services -> DHCP -> Turn "On" DHCP Interface 
>     Enter Server Pool Name (eg. FacStaff, Student, etc.)
>     Enter Default Gateway for that specific pool
>     Enter DNS 
>     Enter Starting IP address for the pool along with Subnet Mask and the maximum amount of users 
>     Click Add

## Assigning IP helper Addresses 

>     en
>     config t 
>     interface (vlan you want to assign a helper address to)
>     ip helper-address (IP of DHCP server) 

## Issues Encountered 

I didn't end up running into many issues with this lab, everything was pretty straight forward the only thing that did end up costing me a tiny bit of time was the adding of server pools. I knew how to create them and what information needed to be added but I somehow kept on forgetting to click the actual add button at the end. So I kept thinking server pools were being created when they never were. This was just a silly mistake that I ended up noticing in not too long though so it worked out decently fine. 