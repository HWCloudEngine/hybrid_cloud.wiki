**we  should be focus at the most priority tasks as following:**

- HCC:
  -  Fix the HCC demo bugs (if any) – Lionel & Shachar
  - Agent-less presentation for customers - Dror
  
- Agent less validation for vCloud (without coding)- Lionel
- Technical slides about the agent less for the PDCP - Dror & Eshed

**Following our discussion today here are some comments and action items:**

1.	Verify the agent-less solution (without coding) for:
	2.	AWS – done, includes implementation for HCC
	3.	HWS – Feng, who can help us to install it in our LAB? I think it’s better to check vCloud before – what do you think?
	4.	vCloud – in progress. Our LAB is not stable – Feng, who can check it? 
	5.	Azure  - will be done after the PDCP
	
   Since we have few weeks of holidays in Israel (only few working days), it seems we can validate only the vCloud for the PDCP. 


2.	Technical materials for TDR2 & PDCP
The PDCP will be held at the end of September 2015. 
Dror & Eshed to send technical materials about the agent-less to Lili and Wangfeng ASAP

3.	Multiple NICs support. 
    We have 2 options:
   
     (a)	Assign to the VM AWS NIC per Neutron port:
       
       - On the VM, route should be added per hIPs.
       
    (b)	Assign only one AWS NIC to the VM and route the packet on the Hyper Node. 
       - Create additional route in the namespace of the VM in the Hyper Node, while a default route or specific routes can be pre-defined as a static routes (TBD: check if we can do it using DHCP option in AWS).

4.	Per Lili request we should focus on the following 4 things:
(a)	100% FS API compatibility
(b)	X10 scalability in the data plane
(c)	Reduce the performance by 20%
(d)	HA support – no SPOF
Dror – to make sure our plan is aligned with these goals

5.	Open source:
a.	Tricirlce – redesign & coding
b.	Hybrid Cloud – from Github to Stackforge
 - Dror & Wangfeng to schedule a meeting with Lili, Ayal, Eran (chief architect of the open source team) & Eshed 
 - Eran & Ayal to present the strategy, tasks and the needed resources
