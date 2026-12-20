---
title: "Enterprise Network Design Primer"
description: Recently, I got to learn about enterprise network design in school. I think it is pretty important, so I'm writing it down for future reference.
date: 2026-10-24T19:55:42-04:00
image: 
tags:
categories:
    - Personal Research
comments: false
---

1. There are 4 key principles of a good network design:
	1. Hierarchical: There are different levels in a network and each level is in charge of different things.
	2. Modularity: Network devices can be grouped into modules and operate as an independent module. A disruption in one module does not affect other modules. Isolation is the keyword.
	3. Flexibility: The network should be able to handle any upgrades/modifications in the future.
	4. Resiliency: The network should be able to resist failure in abnormal or malicious events.
2. There are two popular hierarchical network design for enterprise/ campus networks.
	1. 3-tier network design: Classic access, distribution and core tiers.
	![Network_Design_Primer_1.png](Network_Design_Primer_1.png)
	2. Collapsed core network design: Access and distribution tiers. ![Network Design Primer 2.png](Network_Design_Primer_2.png)
3. A brief refresh on the network tiers:
	1. Access tier: This tier is connected to users. Provides layer 2 connectivity to users. 
	2. Distribution tier: This tier is used to connect access switches together. It also forms the demarcation layer between layer 2 and layer 3 (usually). It is usually the default gateway for a VLAN.
	3. Core tier: This tier is used to connect multiple access-distribution blocks together. Consider this only when the number of access-distribution blocks is more than 2. Not compulsory actually!
4. Connections:
	1. Access-distribution connections
		1. There are usually two switches in the distribution tier.
		2. The access tier can consist of multiple switches. Each switch in the access tier must be connected to all 2 switches in the distribution tier.
	2. Distribution-distribution connections
		1. Distribution tier switches must be connected to each distribution switch in a full mesh topology.
		2. The number of connections required becomes n*(n-1)/2 where n is the number access-distribution block.
		3. And remember most routers have less interfaces than switches! You may run out of ports with this design.
		![Network Design Primer 3.png](Network_Design_Primer_3.png)
	3. Distribution-core connections:
		1. A core layer can be introduced to reduce the complexity and number of wires required to interconnect different access-distribution block.
		2. The number of connections required becomes 2n where n is the number access-distribution block. It is a pretty significant reduction in complexity.
		![Network Design Primer 4.png](Network_Design_Primer_4.png)
5. The basic building block of an enterprise network is an access-distribution block.
	1. The collapsed core design is an access-distribution block.
	2. We can have an access-distribution block for a building or a floor.
6. Another basic building block of enterprise network is the service block. It is mainly for centralized services for the whole network such as DHCP, DNS servers, WLAN Controller etc.
## Deep Dive into Access Tier Designs
1. Let's explore the design of access tier in greater detail.
	1. Looped design
	2. Loop-free design
	3. Routed access
	4. Virtual Switch
	5. Software defined access
2. The looped access tier is the simplest design.
	1. This design assigns VLAN based purely on function. Eg. there is a VLAN for finance, HR, research etc. 
	2. As such, VLANs will span multiple switches. It causes the network to be vulnerable to layer 2 loops, thus, we need Spanning Tree Protocol to block certain ports to prevent broadcast storms.
	3. The main disadvantages of this model are the lack of load balancing and delay in stabilizing the network when the network topology changes.
	4. Some of the disadvantages can be mitigated by using Per VLAN Spanning Tree or Multiple Spanning Tree.
	![Network Design Primer 5.png](Network_Design_Primer_5.png)
3. Loop-free design is an access-tier design that ensures no layer 2 loops are created.
	1. It is achieved by assigning VLANs per access switch. 
	2. It removes the need of STP, eliminates delay and ensures all bandwidth are used.
	![Network Design Primer 6.png](Network_Design_Primer_6.png)
4. The loop-free design pattern can co-exist with function-based VLAN assignment.
	1. Say each switch needs to support 3 VLANs, data, management and voice VLANs. We can assign unique VLANs and subnets to each VLAN.
	![Network Design Primer 7.png](Network_Design_Primer_7.png)
	2. However, management of VLANs and ACLs becomes cumbersome.
5. Routed access is an access tier where layer 3 starts as soon as traffic leaves the switch for the distribution layer.
	1. It requires the switches to be layer 3 capable. It can also be thought of an extension of the loop-free design.
	2. It has all the benefits of the loop-free design and enables consistent VLAN numbering across access switches since VLANs does not span switches. However, it should be noted that VLAN 10 on switch level 1 is not in the same broadcast domain as VLAN 10 on switch level 2.
	![Network Design Primer 8.png](Network_Design_Primer_8.png)
	3. The IP address range of VLAN 10 switch 1 is also different that that of VLAN 10 switch 2.
6. Virtual switch system is an interesting design that combines two physical switches in the distribution layer into a single logical switch. This design allows you to span VLANs across access switches without penalty.
7. SD-Access stands for software defined access. It is basically the concept that software will create VLAN configurations and perform VLAN assignments. I will focus less on this one haha.
## Oversubscription Ratio
1. One important concept in network design is the bottleneck and oversubscription ratio.
2. Bottleneck occurs when the rate of input is higher than the rate of output. For example, say you have a switch with 48 1Gbps ports and 4 10Gbps uplink ports. Since 40Gbps < 48 Gbps, a bottleneck is present. 
3. The gist of oversubscription ratio is that users do not usually use all the bandwidth at the same time. Thus, what level of bottleneck is acceptable?
4. Cisco provides soft recommendation for each boundary in the 3-tier architecture. If the usage requirements is higher than expected, then the ratio should be decreased to reduce bottlenecking.
5. Oversubscription ratio of access-distribution layer should be up to 20:1 while that of core-distribution layer should be 4:1.

## Reference
1. https://www.ciscolive.com/c/dam/r/ciscolive/apjc/docs/2025/pdf/BRKENS-1501.pdf
2. https://www.ciscolive.com/c/dam/r/ciscolive/emea/docs/2023/pdf/BRKENS-2031.pdf
3. https://www.cisco.com/c/en/us/td/docs/solutions/Enterprise/Campus/campover.html
4. https://www.cisco.com/c/en/us/td/docs/solutions/CVD/Campus/cisco-campus-lan-wlan-design-guide.html