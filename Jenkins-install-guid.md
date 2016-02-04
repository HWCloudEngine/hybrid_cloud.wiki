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
* Excute the command below by jenkins to generate a key pair into /var/lib/jenkins/.ssh/ 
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