#Gerrit brief user guide#
##gerrit web url
gerrit web url: [http://202.96.135.238:8000](http://202.96.135.238:8000)
##register a user##
1. Provide your github username and a password to login in gerrit to the administrator, note that the username should be the same as your github’s, but the password should not.
2. The administrator will register your username on gerrit server:  
htpasswd -b $gerrit_site/etc/passwd userName userPassword  
3. Set your email address and public ssh key
type gerrit web url in the brower, and type your username and password:  
![logon in](https://cloud.githubusercontent.com/assets/16913478/12810855/bef60c96-cb63-11e5-8bed-3a8f9c2967bf.png)

Note that you could not sign out the gerrit, if you have other user logon in, please clear the cookie, restart the browser, and then logon in with the new username.
On the first logon in, you will read the page below, please register your email address and public ssh key as the guide. **Please note that the email address should be the same as your github’s.**
![register email and ssh-key](https://cloud.githubusercontent.com/assets/16913478/12811101/3da38432-cb65-11e5-93f8-03cbcb1b0487.png "register email and ssh-key")

If you did not register email on the first logon, you can find the entry at the top right corner:  
$username->settings->Contact Information & SSH Public Keys:
![how to register email ssh-key](https://cloud.githubusercontent.com/assets/16913478/12811132/6f71a96c-cb65-11e5-8511-7f85bb6a6a32.jpg "how to register email & ssh-key")

When you registered the email address, you will receive a confirm email from hybridcloud_a@sina.com, please login in your email box and click the confirm url.
4. Ask the administrator to grant your access rights if necessary. You will get the PUSH and READ rights to /refs/for/refs/* by default.
##Submit the changes##
###git-review install and settings###
Install git-review plug-in [reference](https://www.mediawiki.org/wiki/Gerrit/git-review)：  
ubuntu ：*sudo apt-get install git-review*  
Windows：install git; install python 3.4.2 or 2.7.8 or upper version; and add python.exe and python scripts dir to the system parameter PATH; run git bash as administrator and run the install command: pip install git-review:  
![install git-review](https://cloud.githubusercontent.com/assets/16913478/12811262/4d9deb38-cb66-11e5-8503-6097524a067f.png "install git-review")

###Set the username and email when you first run the git:###
```
	git config --global user.email "you@example.com"  
	git config --global user.name "Your Name"  
```  
If you mistake the settings, you could use the command below to correct them:  
```
	git commit --amend --author='Your Name <you@example.com>'  
```
clone your project from github:  
```
	cd $git_dir/  
	git clone git@github.com:toddyLee/gerritTest.git  
```  
create the git-review configure file “.gitreview” at the root dir of git project; set the project and defaultbranch according to your working project, and please do not change the host/port in the file:  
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

Run the command below to config your gerrit name, please do not add extra spaces:  
```
	git review -s  
```  
![git-review config username](https://cloud.githubusercontent.com/assets/16913478/12811293/82028ee2-cb66-11e5-9e60-2f5a22d5e58e.png "git-review config username")
###edit your codes and commit
```
	git add .  
	git commit –m “your commit”  
	git review  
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
If you want others to review the change, please clock the “add…” icon and type their username or email address to add reviewers.**Please note that you’d better review the code in order (down to up by default), for the change will not be sync to github until you solve the conflicts.**  
![alt text](/path/to/img.jpg "post a review")

If approved you can find the submit icon, click it, the change will sync to github if there were no conflicts.  
![alt text](/path/to/img.jpg "submit a change")

##Add a comment
Users can add comment to the change files, click the file under the “Files” item to open it:  
![alt text](/path/to/img.jpg "open a change file")

Click the little yellow dictionary icon, type your comment in the input text field, and click “Save”:  
![alt text](/path/to/img.jpg "add commnet to file")

**Note that others could not read the comment now, you should post your review. You may mark the score as 0 if you have no opinion.**  
![alt text](/path/to/img.jpg "post commnet")

Other user can read the comment when he logon in:  

![alt text](/path/to/img.jpg "read commnet")

##Grant access rights (administrator)
###Logon on gerrit as admin  
###Create project if necessary  

For example, create a project of cloud_manager:  
![alt text](/path/to/img.jpg "create cloud_manager project")

Another way, you can create a project by command line:
```
	ssh huawei@162.3.253.20  
	su – gerrit  
	cd  ~/gerrit_site/git/  
	ssh -p 39418 admin@202.96.135.238 gerrit create-project –name cloud_manager  
```
then delete the project and clone a copy from github:  
```
	cd ~/gerrit_site/git/  
	rm cloud_manger –rf  
	git clone git@github.com:Hybrid-Cloud/cloud_manager.git  
```  
###Create reviewer group
![alt text](/path/to/img.jpg "create cloud_manager group")

###Add people to reviewer group  
Find the group name by Peoplelist groupreviewers_for_cloud_manager, type the user name at Member item then click “Add”. Refresh the browser if you can not read the added username.  
![alt text](/path/to/img.jpg "add people to group")

###Grant the Code review and submit rights to reviewer group  
Projects->list->cloud_manager->Edit->Add Reference  
![alt text](/path/to/img.jpg "add reference1")

Add ”Label Code-Review” & ”Submit” rights to ”reviewers_for_cloud_manager” group under “Reference: refs/heads/*”.  
Grant ”Label Code-Review” right:  
![alt text](/path/to/img.jpg "add Label Code-Review right")

Grant “Submit” right:  
![alt text](/path/to/img.jpg "add Label Submit right")  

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
