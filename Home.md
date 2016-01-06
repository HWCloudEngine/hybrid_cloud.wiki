>**More** and more enterprise are thinking about how to leverage the usage of private cloud and public cloud. Public cloud have very good scalability and have cost advantage in many cases, while Private cloud have more security assurance and have more feasibility for IT administrator. It is a hard decision to choose just one of them.
A traditional Cloud Broker can provider a basic multi-cloud management function, but it is not a good experience for the administrator, since they still feels like they are using multiple separated clouds with a unified UI style. What's worse is that they need to learn one more type of operational mode and API besides the existing clouds APIs.

>A hybrid cloud solution is required. It should provide smooth inter-cloud management which makes you feels just like managing one cloud, and it should provide a existing standard API and operational mode which makes you shorten learning curve and easy to integrate with industry existing services.

>This Hybrid Cloud Project is targeting to find such a solution.

# Hybrid Cloud Typical Use Case
A typical web application is composed with 3 different tiers, the load balancer tier, the web front tier, and the app backend tier. To maximum the bandwidth usages(Public cloud alway have much more internet bandwidth than private cloud), and also keep security sensitive part under control. Deploy non-critical Application (Web Front) in multiple suitable Public cloud and deploy critical application(APP backend) in private cloud is an good practice. Most End-user data flow will be terminated in web front after they access most static web pages, and very few data will come to APP backend. This will obviously improve end-user experience. 
![Cross Cloud Deployment Use Case](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/master/doc/image/home/hybrid_cloud_use_case_deployment.png)

In some cases, user would not like to put anything in public cloud if not necessary. User would like to put all parts of the application in private cloud usually, and they would like to scale the web front end in case of there is a 'Cloud Burst' comes. For example, I have a online shopping mall in my private cloud, the system resource and internet bandwidth is enough in normal case. But there will have a bottleneck in big festival period, so I would like to scale out my application to public cloud in that period, and I would like to scale in my application back to private cloud after the big festival. 
![Cloud Burst Use Case](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/master/doc/image/home/hybrid_cloud_use_case_scaling.png)

Public cloud resource is cost saving in some cases, user would use the public cloud resource to do some new system development and testing, and then deploy it into the private cloud for enterprise internal usage. There are also some inverse use case. User would use their private cloud to do the development and testing infrastructure for some security and latency sensitive reason, and then deploy it into the pubic cloud for public usage.
![Cross Cloud Migrate/Clone Use Case](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/master/doc/image/home/hybrid_cloud_use_case_migrate.png)

In traditional private cloud solution, if one enterprise user want to recovery application from disaster, he need create three data center in two different location typically. This is a high cost solution. By introducing hybrid cloud solution, user can use one or two public cloud as his private cloud recovery point.
![Cross Cloud DR Use Case](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/master/doc/image/home/hybrid_cloud_use_case_dr.png)  


# Hybrid Cloud Challenges
The first challenge to provide a good hybrid cloud solution is the API Model. Different clouds are using very different model to manage their resources. For example, AWS use subnet based ACL rules and VM based security group to enforce the tenant security, Openstack use tenant project based Firewall and VM based security group instead, while Vmware vCloud only prvide tenant based firewall. AWS use AMI as the image management method, Openstack use Qcow2, vCloud use OVF, and Azure use VHD. Different clouds also have some basic function different, if we take Openstack as an API function baseline, AWS have 90% same API functions, Vmware vCloud only have 60%, and Azure have about 70%. 
In traditional Cloud Broker solution, user need to know the difference between under-layer clouds. Even the solution provide a unified Portal and API for the user to operate under-layer clouds, user still need to specify different parameters when applying resource in different cloud. Even worse thing is that user need to learn the new hybrid API model as well as all the underlay cloud model.
Could we find a new solution which could provide a real unified API model across different clouds? Could we make the hybrid API same as one of existing industry standard API?
![Unified API Model Chanllenge](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/master/doc/image/home/hybrid_cloud_challenge_deployment.png)  

The second challenge is how to simplify the network connectivity across different clouds. In traditional Cloud Broker solution, user need to connect one virtual network in cloud A with anther virtual network in cloud B, by using some manually created VPN or dedicated line. This method makes the network management very hard, user need to do a lots of configuration work after they create a virtual network in any cloud, and user do not know when would the IP address in one cloud conflicted with another cloud, and how many addresses are available. In some cases, if the user need a layer 2 network across different clouds for VM migration and Floating IP switching purpose, it would be a mission impossible in traditional solution.
Could we find a new solution which could provide a seamless network management across different clouds? Could we support layer 2 or layer 3 virtual network connectivity across clouds, and the user feels like they are operating on a single cloud?
![Seamless network connectivity Chanllenge](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/master/doc/image/home/hybrid_cloud_challenge_network.png)  

In some cases, user do not only apply resources in each cloud, they also need to move/clone resources across clouds. In traditional Cloud Broker solution, it is hard to do such movement since each cloud have different type of hypervisor, different type of storage, different type of security model and network capabilities.
Could we find a new solution which could provide a smooth workload move or clone management across different clouds? Could we support the user just do a simple click and then everything done automatically?
![Smoothly move/clone resources Chanllenge](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/master/doc/image/home/hybrid_cloud_challenge_migrate.png)  


# Hybrid Cloud Solution Introduction
To solve all the above challenges, Huawei initiate this hybrid cloud solution project. 
In this solution, we will have two parts of building blocks. One is the Cloud Broker part, it works like a traditional multi-cloud broker, which proxy all kinds of under-layer clouds including vmware private cloud, openstack private cloud, and public clouds like AWS, Azure, and also Openstack based public cloud. The big different between this new cloud broker with a traditional cloud broker is that the new broker will fully compatible with standard Openstack API. This have a very big advantage, user can integrate their services or third-party services with the hybrid cloud. Once the user could manage Openstack, he or she could manage AWS and Vmware cloud without changing any code.
The second part is the Cloud GW (GW is short for Gateway). The Cloud GW is cloud related, each cloud have different Cloud GW. The cloud GW is also feature dependent, different features requires different gateway. The features may include unified management feature, layer 2 or layer 3 network across cloud feature, migration across cloud feature, disaster recovery feature and so on.
![Hybrid Cloud Solution Introduction](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/master/doc/image/home/hybrid_cloud_arch_intro.png?raw=true)

# Hybrid Cloud Features and Demos
We will summarize the finished POC features here, the following contents will be changed after each release. Please find the more detailed technical info inside the project.

## Feature 1 Unified Management of Multiple Clouds
User can use standard Openstack API to manage Vmware vCloud, Openstack private and public cloud, AWS cloud and so on. User can use a unified identity account doing Instance Management, Volume Management, Network Management, Image Management and so on. User can see resource summary according different clouds.
![Unified Management of Multiple Clouds](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/master/doc/image/home/hybrid_cloud_demo_deployment.png)

## Feature 2 App scaling across Clouds
User can use Openstack Heat Orchestrataion functions to scale APP from one cloud to another cloud. User can define a lunch configuration template which could be used in any cloud, and then user can scale application to each different cloud with just one click by given the target cloud instance number. User can also define a calendar schedule policy, and system will automatically scale the app across clouds.
![App scaling across Clouds](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/master/doc/image/home/hybrid_cloud_demo_scaling.png)

## Feature 3 App migrating across Clouds
User can use extended inter-cloud migration API to move APP from one cloud to another cloud. User just need specify the VM and target cloud data center and availability zone, system will automatically do the following work including system image snapshot, inter-cloud transport and conversion, network extending from original cloud to target cloud, VM rebuilding, data volume transport and attaching. User could also choose to not move the system image and just rebuild a VM in new cloud and move the data volume to new cloud.
![App migrating across Clouds](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/master/doc/image/home/hybrid_cloud_demo_migrate.png)

## Feature 4 App Disaster Recovery across Clouds
User can create a volume with disaster recovery feature. When creating a volume in cloud A, user can also specify a replica zone for the volume. If specified, system will do periodical incremental backup across cloud for that volume. If the source cloud became faulty, user could recovery the VM/network/volume with a single click.
![App Disaster Recovery across Clouds](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/master/doc/image/home/hybrid_cloud_demo_dr.png)

## Feature 5 Deploy Docker App across clouds in seconds
With a hybrid cloud infrastructure, user can not only deploy VMs and also deploy Containers across clouds. User can create a kubernetes cluster with multiple MINION nodes across different clouds. Then user could deploy their docker application accross clouds in seconds.
![Deploy Docker App across clouds in seconds](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/master/doc/image/home/hybrid_cloud_demo_docker.png)

## Demos
You can find out a demo recording from the below link. 
![Hybrid Cloud Demo](https://help.github.com/assets/images/site/fork-a-repo.gif)
[![Everything Is AWESOME](http://img.youtube.com/vi/StTqXEQ2l-Y/0.jpg)](https://www.youtube.com/watch?v=StTqXEQ2l-Y "Everything Is AWESOME")
Our live demo system [http://joinedcloud.com/](http://joinedcloud.com/) will be online soon, please keep contact with us. 

