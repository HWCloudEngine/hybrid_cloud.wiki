# Git-Review Configuration Guide #

## Register User ##
Send mail to nash_xiejun@163.com to apply for registering user.
Administrator will help to register user for you.
You need to provider following info to admin.


- User name
- Password
- Email

Admin will register user for you.
After register, please login to gerrit in web UI in [Gerrit of Hybrid-Cloud](http://202.96.135.237:8000/hybrid/)

Go to "Setting->SSH Public Keys" page to add SSH key(id_rsa.pub). Please use the key the same with your github account.


## Install Git-Review ##


- Install pip, please refer to [Pip Install Guid](https://pip.pypa.io/en/stable/installing.html "Pip Install Guid")
- Install git-review: *# pip install git-review*



## Config Git-Review in local git configuration ##
For windowns, use "git bash" to do following config.


- go to loacl git repository
- config git-review user name: *# git config --global gitreview.username <USER_NAME>*
- config git-review remote repository: *# git remote add gerrit ssh://<USER_NAME>@202.96.135.237:39418/badam.git*
- verifcation: *# git review -s*


## Push code to gerrit ##

1. git add --all
2. git commit -m "<YOUR_COMMENT>"
3. git review


----------
More info about how to use gerrit and git-review please refer to following link:

- [https://www.mediawiki.org/wiki/Gerrit/Tutorial](https://www.mediawiki.org/wiki/Gerrit/Tutorial "Gerrit/Tutorial")