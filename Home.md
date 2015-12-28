>**More** and more enterprise are thinking about how to leverage the usage of private cloud and public cloud. Public cloud have very good scalability and have cost advantage in many cases, while Private cloud have more security assurance and have more feasibility for IT administrator. It is a hard decision to choose just one of them.
A traditional Cloud Broker can provider a basic multi-cloud management function, but it is not a good experience for the administrator, since they still feels like they are using multiple separated clouds with a unified UI style. What's worse is that they need to learn one more type of operational mode and API besides the existing clouds APIs.

>A hybrid cloud solution is required. It should provide smooth inter-cloud management which makes you feels just like managing one cloud, and it should provide a existing standard API and operational mode which makes you shorten learning curve and easy to integrate with industry existing services.

>This Hybrid Cloud Project is targeting to find such a solution.

# Hybrid Cloud Typical Use Case
A typical web application is composed with 3 different tiers, the load balancer tier, the web front tier, and the app backend tier. To maximum the bandwidth usages(Public cloud alway have much more internet bandwidth than private cloud), and also keep security sensitive part under control. Deploy non-critical Application (Web Front) in multiple suitable Public cloud and deploy critical application(APP backend) in private cloud is an good practice. Most End-user data flow will be terminated in web front after they access most static web pages, and very few data will come to APP backend. This will obviously improve end-user experience. 
![Cross Cloud Deployment Use Case](https://help.github.com/assets/images/site/fork-a-repo.gif)

In some cases, user would not like to put anything in public cloud if not necessary. User would like to put all parts of the application in private cloud usually, and they would like to scale the web front end in case of there is a 'Cloud Burst' comes. For example, I have a online shopping mall in my private cloud, the system resource and internet bandwidth is enough in normal case. But there will have a bottleneck in big festival period, so I would like to scale out my application to public cloud in that period, and I would like to scale in my application back to private cloud after the big festival. 
![Cloud Burst Use Case](https://help.github.com/assets/images/site/fork-a-repo.gif)

Public cloud resource is cost saving in some cases, user would use the public cloud resource to do some new system development and testing, and then deploy it into the private cloud for enterprise internal usage. There are also some inverse use case. User would use their private cloud to do the development and testing infrastructure for some security and latency sensitive reason, and then deploy it into the pubic cloud for public usage.
![Cross Cloud Migrate/Clone Use Case](https://help.github.com/assets/images/site/fork-a-repo.gif)

In traditional private cloud solution, if one enterprise user want to recovery application from disaster, he need create three data center in two different location typically. This is a high cost solution. By introducing hybrid cloud solution, user can use one or two public cloud as his private cloud recovery point.
![Cross Cloud DR Use Case](https://help.github.com/assets/images/site/fork-a-repo.gif)  


# Hybrid Cloud Challenges
The first challenge to provide a good hybrid cloud solution is the API Model. Different clouds are using very different model to manage their resources. For example, AWS use subnet based ACL rules and VM based security group to enforce the tenant security, Openstack use tenant project based Firewall and VM based security group instead, while Vmware vCloud only prvide tenant based firewall. AWS use AMI as the image management method, Openstack use Qcow2, vCloud use OVF, and Azure use VHD. Different clouds also have some basic function different, if we take Openstack as an API function baseline, AWS have 90% same API functions, Vmware vCloud only have 60%, and Azure have about 70%. 
![Unified API Model Chanllenge](https://help.github.com/assets/images/site/fork-a-repo.gif)  
In traditional Cloud Broker solution, user need to know the difference between under-layer clouds. Even the solution provide a unified Portal and API for the user to operate under-layer clouds, user still need to specify different parameters when applying resource in different cloud. Even worse thing is that user need to learn the new hybrid API model as well as all the underlay cloud model.
Could we find a new solution which could provide unified and seamless API model across different cloud? Could we make the hybrid API same as one of existing industry standard API?



   







