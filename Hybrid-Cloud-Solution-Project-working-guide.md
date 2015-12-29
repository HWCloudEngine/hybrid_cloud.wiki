
> ***Note***: 
> *This guide is for '**shadow projects**' only,  openstack projects should follow opentack workflow. These 'shadow projects' are NOT Real opensource projects, so we don't accept the code contribution except Huawei team.*


Hybrid Cloud Technical Project is a research project, initiated by Huawei ITPL. This project is still under development and include several open resource projects on github:

 - Jacket
 - Birdie
 - BGW
 - ...

We are trying to push these projects to openstack community and we will create new openstack projects. After that,  the projects above will become "***shadow projects***",  which are openstack projects branches and store the code: 

 - Huawei need but not accepted by openstack community
 - under development before commit to openstack community

 
The Working Flow
------

![Working Flow](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/master/doc/image/working_guide/flow_chart.png)

----------


How to make decisions
---
### About team ###

Technical decision maker is architect (LI LI)
Project management decision maker is project manager (Wang Feng)

We have 4 research teams focusing on different features.

 - **Control&Compute team**: located in China, lead by Zhang Sen
 - **Migration&duplication team**: located in China, lead by Zhang Ni
 - **Storage team**: located in China, lead by Yin Wei,
 - **Network team**: located in Israel, manager is Dror Mizrachi, SE is Eshed Gal Or. 

The team leaders above can decide detailed plans and technical issues inside their features.





###Weekly Meeting###
**Purpose:**  
 - Review project status and to-do list
 - Decide project scope and feature's priority
 - Make or modify plan, assign tasks.
 - Coordinate different teams & ask help.
 - Share information

**Time:** 
Every Tuesday, 16:00~17:30(Beijing time), 10:00~11:30(Israel Time)

**Convener:** 
Project Manager

**Attendee:**
 project manager, architect, team leaders, relevant people

**Minutes of meeting:** 
documented on [wiki](https://github.com/Hybrid-Cloud/hybrid_cloud/wiki)

###Technical Review Meeting (TRM)###

**Purpose:**  
 - Review technical issues and designs
 - Make technical decision

**Time:** 
Irregularly, on-demand

**Convener:** 
Architect, designers

**Attendee:**
 architect, project manager,  team leaders, relevant developers
 

----------


How to track features and high level design
---

As the working flow above:

1. Open an new issue on [github issue tracker](https://github.com/Hybrid-Cloud/hybrid_cloud/issues),  labeled as *feature*, and include: 

   - description of feature
   - the link of High Level Design document. The HLD include the interactive flow of different module(service).

2. Everyone can review it. Now we use issue to review. We plan to use gerrit to reivew .
3.  Document HLD design on [wiki](https://github.com/Hybrid-Cloud/hybrid_cloud/wiki).  
4. After developing and testing, manager close this feature.

> **High Level Design (HLD):**
> HLD is the design of a feature. HLD treat services as black box and should include:
> 
>   -  The interactive flow of different services.
>   - The functionality of different services.
>   - The key techniques and component analysis


How to track services functions and design
---
As the working flow above:

 1. According to HLD, submit BP to different sub-projects
 2. Designer design for this BP
 3. Core members review it
 4. If approved, assign this BP to an developer
 
 How to commit and review code
----
As the working flow above:

1. coding
2. commit the code to gerrit to review. The gerrit configuration guide is [here](https://github.com/Hybrid-Cloud/hybrid_cloud/wiki/Git-Review-Configuration-Guide)
3. Core members review the code
4. if approved, merge codes to github project

How to build and test automatically
----

We use Jenkins to build our code and run integration test automatically.
There are two type of triggers in our object, timing trigger and gerrit trigger.

![](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/Hybrid-Cloud-Solution-Project-working-guide/image/How-to-build-and-test-automatically.PNG)

How to report and track bugs
----
As the working flow above, 

 1. report bugs to separated sub-projects, using github issue tracker
 2. Core member review it
 3. if confirmed, core member assign it to a developer
 4. developer coding
 5. developer commit codes
 6. core member review it.
 7. if approved, merge codes to github project
 8. automatically testing
 9. if passed, core member close this bug


How to track other tasks/todos
---
These task/todos means some non-develop tasks, like:

 - Build CI/Environment
 - Prepare marketing event
 - Tasks for openstack community contribution
 - etc...

We use the issue tracker of github project *hybrid_cloud* to track these tasks/todos, which labeled as 'task'


