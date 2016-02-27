#How to work with Hybrid cloud CI

Main flows
===
	
![Main CI Flows](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/master/doc/ci/ci_flow.png)
	
	
What you should do
===

As a feature leader, you should:

 - Create new project, comply with directory standard.
 - As the designer of your features, submit BP and design of your project to Gerrit
 - As the reviewer of your projects, approve or decline the source codes submitted by your team, on Gerrit
 - As a member of Technical Review Meeting (TRM), review the BP and design of other project, on Gerrit

As a Developer, you should 

- As the designer of your features, submit BP and design of your project to Gerrit
- Write source codes of new features 
- Write test cases codes of new features
- Write installation script
- Commit all above to Gerrit to review.
- Modify codes according reviewer's comments 
- Fix bugs according test report  

How to create project 
===
**this section is not really tell you how to use github, this section describes our sub-projects standards.**

### 混合云子项目分类

从解耦程度，分为三类项

 1. 独立服务。提供rest api服务，通过rest api与其他服务交互。如nova，cinder，cloud manager
 2. 插件。基于已有项目的插件机制，提供新的特性，不提供rest api服务，不改动已有项目的已有代码。Nova driver、cinder volume driver等，如jacket 	
 3. 增强项目。项目A内全部或部分代码是基于已有项目B增强，需要改动已有项目B的已有代码，而该代码与已有项目B与核心项目无关，或不能被项目B接受。
		
		Note: 增强代码的责任人为项目A的reviewer，需要保证增强代码不会影响已有项目B的功能。

### 项目目录结构

根据以上项目分类，项目目录结构结构如下。

	<project_name>
		├─readme.md
		├─<project_name>.py # for install/uninstall/restart/etc
		├─<main_folder>
		│    ├─xx.py
		│    └─yy.py 
		├─scripts
		│    ├─xx.sh
		│    ├─xx.bat
		│    └─xx.py  
		└─patches       # patches for other projects.
            ├─common             
            │    ├─cinder
            │    │    └─patch_1.py
            │    └─nova
            │          └─patch_2.py
		    ├─fs_v51     
		    │    ├─cinder
		    │    │    └─patch_1.py
		    │    └─nova
		    │           └─patch_2.py
		    └─os_vl     
		          ├─cinder
		          │    └─patch_1.py
		          └─nova
		                └─patch_2.py

### 分支管理

Github每个工程有以下分支：

	1. master：开发分支，Gerrit提代码到master, jenkins从master下载代码测试。 
	2. nightly_release：jenkins测试代码后，传入到该分支
	3. stable_release_b:  稳定版本代码，保存在该分支
	4. legacy: 保存遗留代码，逐步合入master

除此之外，Github上不允许有其他分支。


How to write codes
===		
***TBD. there are several code style standards and tools.***



How to write test case based on tempest 
===
***wujing's wiki***

			
How to write installation scripts invoked by jenkins 
===
***Lin bin's wiki***

How to using gerrit
===

***lilaingyu's wiki***

###Commit的描述

   - 用英文。
   - 有意义。(“add code of fs to branch” is not a proper commit message)
