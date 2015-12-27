Following our session today with HQ here are some meeting notes and tasks:

 - Remove cloud - Qifei to integrate the remove cloud script (Feng, please FW him this task)
 - HWS – Lionel to validate “agent-less” solution for HWS
 - Vcenter – Dror to verify with Billy what’s the Vodafone deployment – vshield/NSX/F5 etc. (will reflect our solution for VCloud)
 - BGW – Ofer to code the design of BGW
 - LAB – Shachar to reinstall the vcloud in our lab (with Lionel/Wangjun if needed)
 - Open Source  - Nash to push the code (HCC, HN, Nova driver, add/remove cloud scripts) to the new github sub projects e.g. AWS Jacket, Vcloud Jacket etc. 
 - Agent-less for AWS – Lionel to solve the 3 issues: metadata service - check if different IP is OK. Supporting multiple NICs - via post configuration of VM via additional eth per NIC. Configure the routing per source IP based on the new hIP on each VM. 
 - OVS performance – Aviv & Dror – compile the OVS and schedule meetings with HQ & USA managers to understand the problems and their solution
 - MTU issue – couldn’t reproduce in our lab. Need someone in HQ to send pcap to Shachar for further investigation – Wangfeng -  who can take care of it in HQ?
 - POC – Itamar show the below POC using LXC (eventually the tunneling will be done via br-tun). Itamar to check several deployment issues (post configuration, two phase of deployment? etc.). Wangfeng – to explain why you think it’s not a good idea (in my perspective we need to enable the customer to choose one of the following deployment: Agent based / Agent less with HN (additional VM) / Agent less with LXC) ?
 
 - Customer requirements – Dror to check with Billy what are the requirements and deployment of Vodafone and Telefonica.
 - Dev cycle  – All – our code should be pushed to the relevant sub new projects at https://github.com/hybrid-cloud handling by Nash. Please send me your name &  github user (then I’ll FW them together to Nash who will add you to these new sub projects)
 - Meetings – Wangfeng & Dror to schedule two meetings: one for reviewing the BGW design (1.5 hour), the second for highlights from vmware Barcelona (30 min) – Wangfeng, please let me know when we can do it.
