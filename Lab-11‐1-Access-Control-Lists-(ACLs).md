# Access Control Lists (ACLs) 

An ACL is an ordered list of permit and deny statements that a router uses to filter traffic by IP information. Each packet is checked against the statements from top to bottom, the first match decides what happens to it, and any packet that matches nothing is dropped by an invisible "deny all" at the end of every ACL. This means an ACL that only has deny statements blocks everything, so a permit any (or permit ip any any) is almost always added as the last line.

An ACL does nothing until it is applied to an interface (or VTY line) in a direction. Inbound means the router checks packets as they arrive on the interface, before routing. Outbound means the router checks them after routing, as they leave.

## Terminology 

| Term | What it is |
| --- | --- |
| Standard ACL | Filters on the source IP address only. Numbered 1-99, or named. |
| Extended ACL | Filters on protocol, source and destination IP, and source and destination port numbers. Numbered 100-199, or named. |
| Wildcard Mask | 255.255.255.255 minus the subnet mask, ex. a /24 (255.255.255.0) has the wildcard mask 0.0.0.255, and a /30 (255.255.255.252) has 0.0.0.3. A 0 bit must match, a 1 bit is ignored. |
| access-group | The command that applies an ACL to a router interface. |
| access-class | The command that applies an ACL to VTY lines (Telnet/SSH access to the router itself). |

## Configuring a Standard ACL 

A standard ACL can only match the source address, so it is placed as close to the destination as possible. If it were placed near the source, it would block that traffic to every destination, not just the one you meant to protect.

To create a named standard ACL, enter these commands on the router:
>     enable
>     configure terminal
>     ip access-list standard (ACL Name)
>      deny (Source Network Address) (Wildcard Mask)
>      permit any
>      exit

Then apply it to the interface, in the direction the traffic needs to be checked:
>     interface (Interface ID)
>      ip access-group (ACL Name) in
>      end

### Example

block the 192.168.11.0/24 network from reaching the networks behind R3, but let everything else through.
>     ip access-list standard STND-1
>      deny 192.168.11.0 0.0.0.255
>      permit any
>      exit
>     interface serial 0/0/0
>      ip access-group STND-1 in
>      end

## Configuring an Extended ACL

An extended ACL can match the protocol, source, destination, and port, so it is placed as close to the source as possible. That way unwanted traffic is dropped early and does not cross the rest of the network.

To create a named extended ACL, enter these commands on the router:
>     enable
>     configure terminal
>     ip access-list extended (ACL Name)
>      deny ip (Source Network) (Wildcard) host (Destination IP)
>      permit ip any any
>      exit

Apply it to the interface:
>     interface (Interface ID)
>      ip access-group (ACL Name) out
>      end

### Example 

block the 192.168.10.0/24 LAN from reaching the host 200.200.200.1, but allow everything else.
>     ip access-list extended EXTEND-1
>      deny ip 192.168.10.0 0.0.0.255 host 200.200.200.1
>      permit ip any any
>      exit
>     interface serial 0/0/0
>      ip access-group EXTEND-1 out
>      end

## Issues 

For the most part I really never ran into any issues throughout the lab, all the configurations ended up working how they were supposed to and all systems were able to reach wherever they needed. 