## 1. Material preparation
* Ubuntu 14 VM
* VM should be able to connect to Internet
* JDK 1.7++ and Environment Variables should be configed in /etc/profile
```
export JAVA_HOME=YOUR JDK path
export CLASSPATH=${JAVA_HOME}/lib
export PATH=${JAVA_HOME}/bin:$PATH
```
* You have to register a git account, And to be invited into Hybrid-Cloud Project  

## 2. Installation Steps
* Excute the command below by jenkins account to generate a key pair into /var/lib/jenkins/.ssh/ 
```
su - root
su - jenkins
ssh-keygen -t rsa
```
* Excute the update and install script  in the page [jenkins-derbian](http://pkg.jenkins-ci.org/debian/)

* If you meet any failure during the command upon, You can try 
```
apt-get -f install
```
* Install git-core for jenkins
```
apt-get install git-core
```
## 3. Jenkins Pre-Configration
* Update the plugins
  On the mainpage of jenkins(goto http://localhost:8080 to explore jenkins after you install it), You can find the plugin update page through "Manage Jenkins->Manage Plugins"
  ![plugin_config-1](https://cloud.githubusercontent.com/assets/16911542/13038000/6d7aefa0-d3c7-11e5-909c-a61e170bab5c.jpg)
  Then update all of them
  ![plugin_config-2](https://cloud.githubusercontent.com/assets/16911542/13038083/abf4e1ae-d3c8-11e5-8219-f061d2d4804b.jpg)
* Install the plugins with names "git plugin，HTML Publisher plugin，SSH Agent，multi job plugin". It will install the dependicies of them also.
* Restart jenkins through the url:http://localhost:8080/restart to make the new plugins work.
* Create Credentials
  On the mainpage of jenkins, you cant create Credentials through "Credentials->Global credentials (unrestricted)->Add Credentials" to config a credential to login into the github.
![add_credentials-1](https://cloud.githubusercontent.com/assets/16911542/13038197/8e32d912-d3ca-11e5-9ba1-3d877bce40fb.jpg)
  You have to choose the "SSH Username with private key" selection and copy the text in id_rsa(/var/lib/jenkins/.ssh/) into the "Enter directly" textarea.
* Goto the github account manage page ,and login with your account,and then goto add a ssh key through "SSH Keys->Add SSH key".
  Cope the text in id_rsa.pub(/var/lib/jenkins/.ssh/) into the textarea on the graph below
  ![add_sshkey_github](https://cloud.githubusercontent.com/assets/16911542/13038282/07655ea8-d3cc-11e5-9384-49e0031c3061.jpg)
  After that you can test the connection form the jenkins server to github through the command "ssh -T git@github.com"(under the "jenkins" account). It means the Connectivity is ok when you can see the "Hi xxxxx! You've successfully ...."
  ![test_connection_to_git](https://cloud.githubusercontent.com/assets/16911542/13038444/e2da6194-d3cd-11e5-8c6e-7841d417c25b.jpg)
  Now your jenkins server can excute a github job.
## 4. Job configration
