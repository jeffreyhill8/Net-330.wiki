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

For the most part I didn't run into a large amount of issues, everything went decently well, the only issue I did run into was the fact that I forgot to assign some of the VLANs IP addresses. Since the multilayer switch never ended up having IP addresses assigned to each of the VLANs whenever I tried to ping out the current switches network it would always fail, so it took me some time to realize which configuration file was correct and not. After a little bit of troubleshooting however I ended up understanding where I went wrong and once fixed everything worked the way it was supposed to. 