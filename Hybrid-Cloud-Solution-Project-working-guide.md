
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

Launchpad bugs are used to track known issues and defects in HybridCloud software.

###Bugs reference###

Here are the different fields available in Launchpad bugs, and how we use them within the OpenStack project.

**Status**

|status|description
|:--|:--
|New|The bug was just created
|Incomplete|The bug is waiting on input from the reporter
|Confirmed|The bug was reproduced or confirmed as a genuine bug
|Triaged|The bug comments contain a full analysis on how to properly fix the issue
|In Progress|Work on the fix is in progress, bug has an assignee
|Fix Committed|The branch containing the fix was merged into master
|Fix Released|The fix is included in the proposed/* branch, a past milestone or a past release
|Invalid|This is not a bug
|Opinion|This is a valid issue, but it is the way it should beWon't Fix	This is a valid issue, but we don't intend to fix that

**Importance**

This should be set when the status reaches Confirmed stage. It is a combination of short-term impact (unavailability of a feature), long-term impact (data corruption, security breach), number of people affected, and presence of a documented workaround. Use these as guidelines:

|status|description
|:--|:--
|Critical|Data corruption / complete failure affecting most users, no workaround
|High|Data corruption / complete failure affecting most users, with workaround;Failure of a significant feature, no workaround
|Medium|Failure of a significant feature, with workaround;Failure of a fringe feature, no workaround
|Low|Small issue with an easy workaround;Any other insignificant bug
|Wishlist|Not really a bug, but a suggested improvement
|Undefined|Impact was not assessed yet

Note that presence of Critical bugs will delay the release.

**Assigned To**

The person currently working to fix this bug. Must be set by In progress stage.

**Milestone**

The milestone we need to fix the bug for, or the milestone/version it was fixed in.

**Tags**

Free-form tags you can use to search bugs with. Here is the list of official tags.

**Bugs lifecycle**

Bugs go through multiple stages before final resolution.

**Confirming & prioritizing**

This stage is about checking that a bug is real and assessing its impact. If you are lacking information to properly reproduce or assess the importance of the bug, you should ask the original reporter for more information and set the bug to:

	*Status: Incomplete

	Once you have reproduced the issue (or are 100% confident that this is indeed a valid bug), you should set:

	*Status: Confirmed

	If you're a core developer or a member of the project bug supervision team, you should also prioritize the bug:

	*Importance: <Bug impact> (see above)

**Debugging (optional)**

This optional stage is about determining how to fix the bug and posting the solution in the comments. Sometimes the implementation of the fix will be straightforward and you would jump directly to bugfixing, but in some other cases, you would just post your complete debugging analysis and give someone else the opportunity of fixing the bug. Then you should ask a core developer or bug supervisor to set:

	*Status: Triaged

**Bugfixing**

At this stage, a developer will work on a fix. During that time, in order to avoid duplicating the work, he should set:

	*Status: In progress

	*Assignee: <yourself>
	When the fix is ready, he will propose the change and get it reviewed.

Note that Gerrit will automatically set the status and assignee when a change is proposed that mentions the bug number.

**After the change is accepted**

Once the change is reviewed, accepted, and has landed in master, it will automatically move to:

	*Status: Fix Committed
	
When the fix makes it into a milestone or a proposed/* release branch, it will automatically move to:

	*Milestone: Milestone the bug was fixed in
	*Status: Fix Released

How to track other tasks/todos
---
These task/todos means some non-develop tasks, like:

 - Build CI/Environment
 - Prepare marketing event
 - Tasks for openstack community contribution
 - etc...

We use the issue tracker of github project *hybrid_cloud* to track these tasks/todos, which labeled as 'task'