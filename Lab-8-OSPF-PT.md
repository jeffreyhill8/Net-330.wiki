# OSPF (Open Shortest Path First) 

OSPF is a dynamic link-state routing protocol that uses a mathematical algorithm in order to determine the best path to every IP destination within the network. Meaning if you have a large network of lets say 100-500 routers that all are running OSPF, each router would know how to reach every destination within the network via the most optimal path. 

## Terminology 

| Term | What It Is |
| --- | --- | 
| Network Address | 1 Less then the First Usable IP address, ex. If the first usable IP address for a router is 10.15.1.1 the Network Address Would be 10.15.1.0 | 
| Wildcard Mask | 255.255.255.255 Minus the given subnet mask, ex. For a /24 address 255.255.255.0 its Wildcard Mask would be 0.0.0.255 | 

## Configuring OSPF on Routers 

In order to configure a router to use OSPF you need to routers network address as well as a wildcard mask. 

>     enable
>     config t
>     router ospf 1 
>     network (Network Address) (Wildcard Mask) area 0
>     end 

## Examples for Lab 8 

### Border-Router1

>     enable
>     configure terminal
>     router ospf 1
>     network 10.15.1.0 0.0.0.7 area 0
>     end

### DataCenter-Router3

>     enable
>     configure terminal
>     router ospf 1
>     network 10.15.1.0 0.0.0.7 area 0
>     network 10.15.1.20 0.0.0.3 area 0
>     network 10.15.1.32 0.0.0.3 area 0
>     end

### East-Router2

>     enable
>     configure terminal
>     router ospf 1
>     network 10.15.1.20 0.0.0.3 area 0
>     network 10.15.20.0 0.0.0.255 area 0
>     end

### West-Router4

>     enable
>     configure terminal
>     router ospf 1
>     network 10.15.1.32 0.0.0.3 area 0
>     network 10.15.40.0 0.0.0.255 area 0
>     end