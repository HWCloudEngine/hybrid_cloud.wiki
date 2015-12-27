

>    -- 王烽 (介绍我们的项目运作和管理方式，说明特性提交流程、代码提交流程、CI/CD流程、外部项目的集成流程)

> ***Note***: 
> *This guide is for '**shadow projects**' only,  openstack projects should follow opentack workflow these 'shadow projects' are **NOT** Real opensource projects, so we don't accept the code contribution except Huawei team.*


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

The Flow:

1. Open an new issue on [github issue tracker](https://github.com/Hybrid-Cloud/hybrid_cloud/issues),  labeled as *feature*, and include: 

   - description of feature
   - the link of High Level Design document. The HLD include the interactive flow of different module(service).

2. Everyone review and discuss the HLD under this feature .
4. 3.  Document design on [wiki](https://github.com/Hybrid-Cloud/hybrid_cloud/wiki).  


How to track module functions and design
---


How to report and track bugs
----

How to track other tasks
---
The task/todos means non-develop tasks, include:
 - List item

except:
 - Features
 - Bugs


How to commit and review code
----

How to build and test automatically
----



How to integrate with FusionSphere
-----