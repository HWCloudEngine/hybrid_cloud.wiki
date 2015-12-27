
**Attendee:** 

Wang Feng, Li Li, Zhang Ni, Zhang Sen, Yin Wei,  Dror Mizrachi

**Minutes:**

Here are some updates from the weekly meeting with HQ and AIs:

1. Integration with agent based solution without container – done, currently most of the use cases work successfully. Few issues were found during the DR use case test - Wangjun is checking it. If you need help please let us know.

2. We have to finish the agent less solution without container for vCloud and AWS this month. Next month we’ll work agent less without container on OTC environment and finish the agent based container for vCloud and AWS. 

3. Gerrit – soon we’ll start working on Gerrit (there is some issue with SSH need to be solved before).

4. Non-active projects have been removed from the Github. We’ll deploy the code to the relevant projects: jackets and bambuk. Moving to OpenStack will be done till the end of this month.

5. Nash is working on build environment and integration with testing and CI tools. I ask Feng to make sure that when there is a stable version it also will deploy to our lab too. WangFeng – to check it

6. BGW integration – Dror to schedule a meeting for next week. Ofer – make sure it’s ready to integrate till the end of the month.  Ofer & Lionel to present the options.

7. Supporting multiple external networks (historical issue of DR):

   - WangFeng to clarify what is the problem & requirement
   - Lionel to check if we can support it and how

8. OVS performance  - seems like a big risk when we’re running OVS in VM. According to some performance testing done IN HQ by Woutiany’s  team (40% degradation). 
   - Lili to send us test report + environment
   - Dror & Aviv to start benchmark next week.
   - Itamar & Shachar to check alternatives: Linux bridge, SNAT/DNAT, Geneve  etc.

9. Review of docs will be done in Gerrit. However, for now we need to review it using wiki. Eshed  please review https://github.com/Hybrid-Cloud/hybrid_cloud/issues/3