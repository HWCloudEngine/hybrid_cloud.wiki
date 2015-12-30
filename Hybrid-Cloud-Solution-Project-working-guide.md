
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

###Main Blocks###

![working_flow_blocks](https://cloud.githubusercontent.com/assets/6645169/12047557/5d13265c-af08-11e5-9814-a393f67b51d3.png)






###Detailed Flow###
 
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


#####Blueprints
In addition to tracking implementation status, blueprints can also be used to propose a design and get it approved. Specifically, you can link to an external page that contains your specification, and use the "Design" fields in the blueprint to track the spec approval.

#####Blueprints lifecycle


- Register your blueprint in Launchpad by going to the project page at launchpad.net/$PROJECT and clicking "Register a blueprint"



- Project drivers will approve blueprint by:
 - Setting priority
 - Setting a target milestone, based on the assignee proposal



- Assignee then keeps milestone and implementation status current to reflect progress



- Assignee sets implementation status to "Implemented" when the work is completed


 How to commit and review code
----
As the working flow above:

1. coding
2. commit the code to gerrit to review. The gerrit configuration guide is [here](https://github.com/Hybrid-Cloud/hybrid_cloud/wiki/Git-Review-Configuration-Guide)
3. Core members review the code
4. if approved, merge codes to github project

### Git-Review Configuration Guide ###

##### Register User ##
Send mail to nash_xiejun@163.com to apply for registering user.
Administrator will help to register user for you.
You need to provider following info to admin.


- User name
- Password
- Email

Admin will register user for you.
After register, please login to gerrit in web UI in [Gerrit of Hybrid-Cloud](http://202.96.135.237:8000/hybrid/)

Go to "Setting->SSH Public Keys" page to add SSH key(id_rsa.pub). Please use the key the same with your github account.


##### Install Git-Review ##


- Install pip, please refer to [Pip Install Guid](https://pip.pypa.io/en/stable/installing.html "Pip Install Guid")
- Install git-review: *# pip install git-review*



##### Config Git-Review in local git configuration ##
For windowns, use "git bash" to do following config.


- go to loacl git repository
- config git-review user name: *# git config --global gitreview.username <USER_NAME>*
- config git-review remote repository: *# git remote add gerrit ssh://<USER_NAME>@202.96.135.237:39418/badam.git*
- verifcation: *# git review -s*


##### General steps to use git-review ##

1. git add --all
2. git commit -m "<YOUR_COMMENT>"
3. git review


More info about how to use gerrit and git-review please refer to following link:

- [https://www.mediawiki.org/wiki/Gerrit/Tutorial](https://www.mediawiki.org/wiki/Gerrit/Tutorial "Gerrit/Tutorial")

#####Previewing a Change

Before submitting your change, you should make sure that your change does not contain the files or lines you do not explicitly change:

`git show`

#####Submitting a Change for Review

Once you have committed a change to your local repository, all you need to do to send it to Gerrit for code review is run:

`git review`

When that completes, automated tests will run on your change and other developers will peer review it.

#####Updating a Change

If the code review process suggests additional changes, make and amend the changes to the existing commit. Leave the existing Change-Id: footer in the commit message as-is. Gerrit knows that this is an updated patchset for an existing change:

`git commit -a --amend`

`git review`

#####Understanding Changes and Patch Sets

It’s important to understand how Gerrit handles changes and patch sets. Gerrit combines the Change-Id in the commit message, the project, and the target branch to uniquely identify a change.

A new patch set is determined by any modification in the commit hash. When a change is initially pushed up it only has one patch set. When an update is done for that change, git commit --amend will change the most current commit’s hash because it is essentially a new commit with the changes from the previous state combined with the new changes added. Since it has a new commit hash, once a git review is successfully processed, a new patch set appears in Gerrit.

Since a patch set is determined by a modification in the commit hash, many git commands will cause new patch sets. Three common ones that do this are:


`git commit --amend`

`git rebase`

`git cherry-pick`


As long as you leave the “Change-Id” line in the commit message alone and continue to propose the change to the same target branch, Gerrit will continue to associate the new commit with the already existing change, so that reviewers are able to see how the change evolves in response to comments.

#####Squashing Changes

If you have made many small commits, you should squash them so that they do not show up in the public repository. Remember: each commit becomes a change in Gerrit, and must be approved separately. If you are making one “change” to the project, squash your many “checkpoint” commits into one commit for public consumption. Here’s how:

`git checkout master`

`git pull origin master`

`git checkout TOPIC-BRANCH`

`git rebase -i master`


Use the editor to squash any commits that should not appear in the public history. If you want one change to be submitted to Gerrit, you should only have one “pick” line at the end of this process. After completing this, you can prepare your public commit message(s) in your editor. You start with the commit message from the commit that you picked, and it should have a Change-Id line in the message. Be sure to leave that Change-Id line in place when editing.

Once the commit history in your branch looks correct, run git review to submit your changes to Gerrit.

#####Adding a Dependency

When you want to start new work that is based on the commit under the review, you can add the commit as a dependency.

Fetch change under review and check out branch based on that change:

`git review -d $PARENT_CHANGE_NUMBER`

`git checkout -b $DEV_TOPIC_BRANCH`


Edit files, add files to git:

`git commit -a`

`git review`

Note git review rebases the existing change (the dependency) and the new commit if there is a conflict against the branch they are being proposed to. Typically this is desired behavior as merging cannot happen until these conflicts are resolved. If you don’t want to deal with new patchsets in the existing change immediately you can pass the -R option to git review in the last step above to prevent rebasing. This requires future rebasing to resolve conflicts.
If the commit your work depends on is updated, and you need to get the latest patchset from the depended commit, you can do the following.

Fetch and checkout the parent change:

`git review -d $PARENT_CHANGE_NUMBER`


Cherry-pick your commit on top of it:

`git review -x $CHILD_CHANGE_NUMBER`

Submit rebased change for review:

`git review`

The note for the previous example applies here as well. Typically you want the rebase behavior in git review. If you would rather postpone resolving merge conflicts you can use git review -R as the last step above.


#####Review code
Log in to http://202.96.135.237:8000/hybrid/ to see proposed changes, and review them.

To provide a review for a proposed change in the Gerrit UI, click on the Review button (it will be next to the buttons that will provide unified or side-by-side diffs in the browser). In the code review, you can add a message, as well as a vote (+1,0,-1).

It’s also possible to add comments to specific lines in the file, for giving context to the comment. For that look at the diff of changes done in the file (click the file name), and click on the line number for which you want to add the inline comment. After you add one or more inline comments, you still have to send the Review message (see above, with or without text and vote). Prior to sending the inline comments in a review comment the inline comments are stored as Drafts in your browser. Other reviewers can only see them after you have submitted them as a comment on the patchset.

Any Hybird-Cloud developer may propose or comment on a change (including voting +1/0/-1 on it). Hybird-Cloud project teams have a policy requiring two positive reviews from core reviewers. A vote of +2 is allowed from core reviewers, and should be used to indicate that they are a core reviewer and are leaving a vote that should be counted as such.

When a review has two +2 reviews and one of the core team believes it is ready to be merged, he or she should leave a +1 vote in the “Approved” category. You may do so by clicking the “Review” button again, with or without changing your code review vote and optionally leaving a comment. When a +1 Approved review is received, Jenkins will run tests on the change, and if they pass, it will be merged.

A green checkmark indicates that the review has met the requirement for that category. Under “Code-Review”, only one +2 gets the green check.

For more details on reviews in Gerrit, check the Gerrit documentation.
[Gerrit Documentation](https://www.mediawiki.org/wiki/Gerrit/Tutorial "Gerrit/Tutorial")

How to build and test automatically
----

We use Jenkins to build our code and run integration test automatically.

There are two type of triggers in our object, timing trigger and gerrit trigger.

 - Gerrit trigger will touch off integration test automatically  when we commit codes.

 - Timing trigger will touch off integration performance test automatically at midnight every day.

When Jenkins be trigger, it run some bash scripts and python scripts to finish the integration test.
 - 1. Patches the latest cades 
 - 2. Run integration test
 - 3. Collect test results and Analyse the result.
 - 4. Send email to object members.

![](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/Hybrid-Cloud-Solution-Project-working-guide/image/How-to-build-and-test-automatically.PNG)

After integration test, we can check the result of test on the result of Jenkins object:

![](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/Hybrid-Cloud-Solution-Project-working-guide/image/CI-result.PNG)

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