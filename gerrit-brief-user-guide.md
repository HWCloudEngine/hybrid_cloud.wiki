#Gerrit brief user guide#
##gerrit web url
gerrit web url: [http://202.96.135.235:8081/](http://202.96.135.235:8081/)
##register a user##
1. Open gerrit web url with the browser, click "Sign in":  
![sign in](https://cloud.githubusercontent.com/assets/16913478/12864372/a218f208-ccc3-11e5-87dd-1093b8a02f59.png)  
2. The web will be redirected to Github Sign in page:  
![sign in with github account](https://cloud.githubusercontent.com/assets/16913478/12864386/1534d96e-ccc4-11e5-8949-bbdd2ca1b3a9.png)  
Click the green icon of "Authorize application":  
![authrize](https://cloud.githubusercontent.com/assets/16913478/12864422/944fac88-ccc4-11e5-8395-af56446b2e49.png)  
3. Set your email address and public ssh key  
Note that you could not sign out the gerrit, if you have other user logon in, please clear the cookie, restart the browser, and then logon in with the new account.
On the first logon in, you will read the page below, please register your email address and public ssh key as the guide. **Please note that the email address should be the same as your github’s.**
![register email and ssh-key](https://cloud.githubusercontent.com/assets/16913478/12811101/3da38432-cb65-11e5-93f8-03cbcb1b0487.png "register email and ssh-key")

If you did not find the upper page, you can find the entry at the top right corner:  
$username->settings->Contact Information & SSH Public Keys:
![how to register email ssh-key](https://cloud.githubusercontent.com/assets/16913478/12812773/ee4b3c72-cb6e-11e5-9d3f-77642652ea2d.png "how to register email & ssh-key")

When you registered the email address, you will receive a confirm email from hybridcloud_a@sina.com, please login in your email box and click the confirm url.  
4. Ask the administrator to grant your access rights. Sent your login name to arthur.wangfeng@huawei.com and layu_lee@yahoo.com by email.
##Submit the changes##
###git-review install and settings###
Install git-review plug-in [reference](https://www.mediawiki.org/wiki/Gerrit/git-review)：  
ubuntu ：*sudo apt-get install git-review*  
Windows：install git; install python 3.4.2 or 2.7.8 or upper version; and add python.exe and python scripts dir to the system parameter PATH; run git bash as administrator and run the install command: pip install git-review:  
![install git-review](https://cloud.githubusercontent.com/assets/16913478/12811262/4d9deb38-cb66-11e5-8503-6097524a067f.png "install git-review")

###Set the git username and email when you first run the git:###
```
	git config --global user.email "you@example.com"  
	git config --global user.name "Your Name"  
```  
If you mistake the settings, you could use the command below to correct them:  
```
	git commit --amend --author='Your Name <you@example.com>'  
```
**Please make sure you have added the ssh public key of your local machine to your Github and Gerrit acounts;read the instruction in the previous chapter for reference.**  
clone your project from github:  
```
	cd $git_dir/  
	git clone git@github.com:toddyLee/gerritTest.git  
```  
edit git-review config file **/etc/git-review/git-review.conf**, (another way, create the git-review configure file “.gitreview” at the root dir of git project), add the code below to the config file; set the project and defaultbranch according to your working project, and please do not change the host/port in the file,**the Hybrid-Cloud project should contain its Parent directory,for example,project=Hybrid-Cloud/jacket**:  
```
	[gerrit]  
	host=202.96.135.238  
	port=39418  
	project=gerritTest 
	defaultbranch=master  
	defaultremote=gerrit  
	defaultrebase=0  
```
![git-review config](https://cloud.githubusercontent.com/assets/16913478/12811280/68042f6e-cb66-11e5-99ec-03be25649fb4.jpg "git-review config")

Run the command below to config git review:  
```
	git review -s  
```  
Internally, this does the following:  
- checks whether accessing the remote repository works
- if it doesn't, asks for a username and tries again
- creates a remote called 'gerrit' that points to gerrit
- installs the commit-msg hook  


you may get a notice message below at the first time, type “yes" and confirm, for the config will checks whether accessing the remote repository works; you can also run the command below to check the accessing:  
```
      ssh -vv -p 39418 your-git-name@202.96.135.238
```
![image](https://cloud.githubusercontent.com/assets/16913478/13163272/a86358ba-d6e6-11e5-954f-2691f092d3cb.png)
type your gerrit name, please do not add extra spaces:  
![git-review config username](https://cloud.githubusercontent.com/assets/16913478/12811293/82028ee2-cb66-11e5-9e60-2f5a22d5e58e.png "git-review config username")
###edit your codes and commit
```
	git add .  
	git commit –m “your commit”  
	git review  
```  
If you'd like to submit changes to other branch in the same project, you should switch to the branch and then do it(**Normally you need submit the changes to the default branch "Master", the submits to other branch may fail**):
```
    git branch -r   #check the remote branches
    git checkout -b your_branch_name    #if the branch was not checkout to local dir yet, or ignore this command
    git checkout your_branch_name    #switch to branch
    git branch          #make sure you have switch to the right branch
    #do some coding
    git add .
    git comment -m "comment"
    git review your_branch_name
```  

##Code review
The reviewer will receive a notice email when the committer push a change to gerrit; and the reviewer can read the changes on gerrit web directly:  
![read changes on gerrit web](https://cloud.githubusercontent.com/assets/16913478/12811318/a8aae8a0-cb66-11e5-80a9-b397d70728ee.png "read changes on gerrit web")

Click the subject you can read the change below, and you will find the “reply” and “Code Review+2” icons. Click the “Code Review+2” to approve the change directly, or you can click the reply to do it more:  
- -2	This shall not be merged  
- -1	I would prefer this is not merged as is  
- 0	No score  
- +1	Looks good to me, but someone else must approve  
- +2	Looks good to me, approved  

For a change to be submittable, the latest patch set must have a +2 Looks good to me, approved in this category, and no -2 Do not submit.
If you want others to review the change, please click the “add…” icon and type their username or email address to add reviewers.**Please note that you’d better review the code in order (down to up by default), for the change will not be sync to github until you solve the conflicts.**  
![post a review](https://cloud.githubusercontent.com/assets/16913478/12812805/233af7ba-cb6f-11e5-88d0-cc037eba6800.png "post a review")

If approved you can find the submit icon, click it, the change will sync to github if there were no conflicts.  
![alt text](https://cloud.githubusercontent.com/assets/16913478/12812823/45327b68-cb6f-11e5-9b4f-95729f6f0666.png "submit a change")

##Add a comment
Users can add comment to the change files, click the file under the “Files” item to open it:  
![alt text](https://cloud.githubusercontent.com/assets/16913478/12812845/61f25d40-cb6f-11e5-95d4-b05328591aa0.png "open a change file")

Click the little yellow dictionary icon, or double click the line you want to commit on and then press C,type your comment in the input text field, and click “Save”:  
![add commnet to file](https://cloud.githubusercontent.com/assets/16913478/12812855/76d82848-cb6f-11e5-815b-3ca01a934e9d.png "add commnet to file")

**Note that others could not read the comment now, you should post your review. You may mark the score as 0 if you have no opinion.**  
![post commnet](https://cloud.githubusercontent.com/assets/16913478/12834892/3a8e5af2-cbe6-11e5-8a26-80dc1c27c5bd.png "post commnet")

Other user can read the comment when he logon in:  

![read commnet](https://cloud.githubusercontent.com/assets/16913478/12812865/814324ea-cb6f-11e5-92ce-63a99bc2379f.png "read commnet")

##Grant access rights (administrator)
###Logon on gerrit as admin  
###Create project if necessary  

For example, create a project of cloud_manager:  
![create cloud_manager project](https://cloud.githubusercontent.com/assets/16913478/13132920/e7ea062e-d631-11e5-8a31-fa39d7117ae8.png "create cloud_manager project")  
Another way, you can create a project by command line:
```  
	ssh huawei@162.3.253.20  
	su – gerrit  
	cd  ~/gerrit_site/git/  
	ssh -p 39418 admin@202.96.135.238 gerrit create-project –name cloud_manager  
```
When created a new project, you should synchronize the codes on Github at first. The user who push repository to Gerrit should have the rights below:  
refs/heads/*  
- Push  
- Push Merge Commit  
- Create Reference  
  
It’s recommended that project owner do the synchronization.   
Run the commands at your local working dir:  
```
	cd ~/git/
        git clone git@github.com:Hybrid-Cloud/cloud_manager.git
        cd cloud_manager
        vi .gitreview   
        git review –s #config git review
        git branch –a  # list the branches
        git push gerrit HEAD:refs/heads/master  #push master branch
        # push other branches
        git push gerrit remotes/origin/branch_a:refs/heads/branch_a
        ……
```  
   ![cloud_manager git review config](https://cloud.githubusercontent.com/assets/16913478/13132923/f16d4738-d631-11e5-9ee0-b43449704cc1.png)  

###Create reviewer group
![create cloud_manager group](https://cloud.githubusercontent.com/assets/16913478/12812864/8142c888-cb6f-11e5-9000-8b1fdd1ca01f.png "create cloud_manager group")

###Add people to reviewer group  
Find the group name by Peoplelist groupreviewers_for_cloud_manager, type the user name at Member item then click “Add”. Refresh the browser if you can not read the added username.  
![add people to group](https://cloud.githubusercontent.com/assets/16913478/12812868/81480348-cb6f-11e5-8673-685024b13f8a.png "add people to group")

###Grant the Code review and submit rights to reviewer group  
Projects->list->cloud_manager->Edit->Add Reference  
![add reference1](https://cloud.githubusercontent.com/assets/16913478/12812869/816ab82a-cb6f-11e5-903e-34147383cbea.png "add reference1")

Add ”Label Code-Review” & ”Submit” rights to ”reviewers_for_cloud_manager” group under “Reference: refs/heads/*”.  
Grant ”Label Code-Review” right:  
![add Label Code-Review right](https://cloud.githubusercontent.com/assets/16913478/12812870/816cbb20-cb6f-11e5-9665-3cc562e9e7b4.png "add Label Code-Review right")

Grant “Submit” right:  
![add Label Submit right](https://cloud.githubusercontent.com/assets/16913478/12812873/81706978-cb6f-11e5-8bad-ef5c3ba556c9.png "add Label Submit right")  

###Common Reference and Access:  
refs/heads/*:	same as github branches  
refs/tags/*:	same as github tags  
refs/for/<branch ref>:	Most prominent is the refs/for/<branch ref> reference which is the reference upon which we build the code 	   review intercept before submitting a commit to the branch it’s uploaded to.  

Access:  
Create Reference:	The create reference category controls whether it is possible to create new references, branches or tags.  
Owner:	Users who are members of an owner group can:  
-	Change the project description
-	Create a branch via the ssh command 'create-branch'
-	Create/delete a branch through the web UI
-	Grant/revoke any access rights, including Owner  

Push:	This category controls how users are allowed to upload new commits to projects in Gerrit.  
Push Merge Commits:	The Push Merge Commit access right permits the user to upload merge commits. It’s an add-on to the Push access    right, and so it won’t be sufficient with only Push Merge Commit granted for a push to happen.  
Read:	The Read category controls visibility to the project’s changes, comments, code diffs, and Git access over SSH or HTTP. A user    must have this access granted in order to see a project, its changes, or any of its data.  
Submit:	This category permits users to submit changes.Submitting a change causes it to be merged into the destination branch as soon     as possible, making it a permanent part of the project’s history.  
Code-Review:	For a change to be submittable, the latest patch set must have a +2 Looks good to me, approved in this category, and    no -2 Do not submit. Thus -2 on any patch set can block a submit, while +2 on the latest patch set can enable it.

Ref:
===
 [how to use gerrit](https://www.mediawiki.org/wiki/Gerrit/Tutorial)