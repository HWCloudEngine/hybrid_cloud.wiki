Hybrid cloud support the following POC test cases:
- [Unified deployment of application between the clouds](#ud)
 - [Unified deployment of application between the clouds](#ud1)
- [Migrate vm between the clouds](#mv)
 - [Migrate vm from Openstack to vCloud Director private cloud](#mv1)
 - [Migrate vm from vCloud Director to AWS public cloud](#mv2)
 - [Migrate vm from AWS to Openstack private cloud](#mv3)
- [Scheduled autoscaling between the clouds](#sa)
 - [Scheduled scale out between the clouds](#sa1)
 - [Scheduled scale in between the clouds](#sa2)
- [Disaster recovery between the clouds](#dr)
 - [Disaster recovery from Openstack to AWS public cloud](#dr1)
 - [Disaster recovery from AWS to Openstack private cloud](#dr2)
- [Docker application deployment between the clouds](#da)
 - [Docker application deployment](#da1)

## <a name="ud"/>Unified deployment of application between the clouds
### <a name="ud1"/>Unified deployment of application between the clouds
![](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/jacket/images/testcases1.PNG)
- **Objective**
 - Verify unified deployment emall application in Openstack private cloud, vCloud Director private cloud and AWS public cloud
- **Prerequisites**
 - System in normal state
 - Tenant A has been created in the system
 - The image of emall_backend and emall_front have been registered in the system, and associated with corresponding images on AWS
 - The network of emall_net has been created in tenant A, associated with the subnet emall_subnet
 - The router of emall_router has been created in tenant A, associated with external network and emall_subnet
 - The loadbalance LB has been created in tenant A, associated with emall_subnet, the vip has been associated with floating ip IP_1
 - The emall_backend vm has been created in Openstack cloud in tenant A, tenant network ip is IP_2
- **Test Procedure**
 - Use testuser login portal, use emall_front image to create vm in Openstack cloud, vCloud Director private cloud and AWS public cloud, associate the emall_net, userdata as follows: eip=IP_1 dbip=IP_2
 - Waiting for the virtual machine running, add the vms to the LB pool, visit the emall website through the floating ip IP_1
- **Expected Result**
 - Three emall_front vms have been created successfully
 - The emall web page can be successfully visited

## <a name="mv"/>Migrate vm between the clouds
### <a name="mv1"/>Migrate vm from Openstack to vCloud Director private cloud
![](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/jacket/images/testcases2.PNG)
- **Objective**
 - Verify that vm in Openstack private cloud can be migrated to vCloud Director private cloud
- **Prerequisites**
 - System in normal state
 - Tenant A has been created in the system
 - The image of etherpad has been registered in the system, and associated with corresponding images on AWS
 - Etherpad vm has been created in the system, and the type of magnetic volume has been created and attached to it, a floating ip IP_1 has been associated with it
- **Test Procedure**
 - Use testuser login portal, in tenant A, login and edit etherpad through the floating ip IP_1. Then migrate etherpad vm from Openstack cloud to vCloud Director private cloud
 - When migrating finished, waiting for the virtual machine running, visit the etherpad app through the floating ip IP_1, check the etherpad
- **Expected Result**
 - The vm has been migrated to the vCloud Director
 - The etherpad web page can be successfully visited with edited content

### <a name="mv2"/>Migrate vm from vCloud Director to AWS public cloud
![](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/jacket/images/testcases3.PNG)
- **Objective**
 - Verify that vm in vCloud Director private cloud can be migrated to AWS public cloud
- **Prerequisites**
 - System in normal state
 - Migrate vm to vCloud Director test case has been tested successfully
- **Test Procedure**
 - Use testuser login portal, in tenant A, login and edit etherpad through the floating ip IP_1. Then migrate etherpad vm from vCloud Director private cloud to AWS public cloud
 - When migrating finished, waiting for the virtual machine running, visit the etherpad app through the floating ip IP_1, check the etherpad
- **Expected Result**
 - The vm has been migrated to the AWS public cloud
 - The etherpad web page can be successfully visited with edited content


### <a name="mv3"/>Migrate vm from AWS to Openstack private cloud
![](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/jacket/images/testcases4.PNG)
- **Objective**
 - Verify that vm in AWS public cloud can be migrated to Openstack private cloud
- **Prerequisites**
 - System in normal state
 - Migrate vm to AWS test case has been tested successfully
- **Test Procedure**
 - Use testuser login portal, in tenant A, login and edit etherpad through the floating ip IP_1. Then migrate etherpad vm from AWS public cloud to Openstack private cloud
 - When migrating finished, waiting for the virtual machine running, visit the etherpad app through the floating ip IP_1, check the etherpad
- **Expected Result**
 - The vm has been migrated to the Openstack cloud
 - The etherpad web page can be successfully visited with edited content

## <a name="sa"/>Scheduled autoscaling between the clouds
### <a name="sa1"/>Scheduled scale out between the clouds
![](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/jacket/images/testcases5.PNG)
- **Objective**
 - Verify that it can scheduled scale out vm between the clouds
- **Prerequisites**
 - System in normal state
 - Tenant A has been created in the system
 - The image of emall_backend and emall_front have been registered in the system, and associated with corresponding images on AWS
 - The network of emall_net has been created in tenant A, associated with the subnet emall_subnet
 - The router emall_router has been created in tenant A, associated with external network and emall_subnet
 - The loadbalance LB has been created in tenant A, associated with emall_subnet, the vip has associated with floating ip IP_1
 - Emall_backend vm has been created in Openstack cloud in tenant A, tenant network ip is IP_2
 - The launchconfiguration has been created in tenant A, with the emall_front image, userdata as follows:eip=IP_1 dbip=IP_2
 - Scheduled autoscaling group has been created, with the LB , launchconfiguration, port 80 and one running vm in each cloud
- **Test Procedure**
 - Use testuser login portal, in tenant A, create three schedules, in each cloud the desired vm number is set to two, with the execute time is set to one minute later
 - Wait for the scheduled task completed, the vms have all been running, and visit the emall website
- **Expected Result**
 - To the scheduled time, the scaling group has created one vm on each cloud
 - The emall web page can be successfully visited

### <a name="sa2"/>Scheduled scale in between the clouds
![](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/jacket/images/testcases6.PNG)
- **Objective**
 - Verify that it can scheduled scale in vm between the clouds
- **Prerequisites**
 - System in normal state
 - The scheduled scale out test case has been tested successfully
- **Test Procedure**
 - Use testuser login portal, in tenant A, create three schedules, in each cloud the desired vm number is set to one, with the execute time is set to one minute later
- **Expected Result**
 - To the scheduled time, the scaling group has deleted one vm on each cloud

## <a name="dr"/>Disaster recovery between the clouds
### <a name="dr1"/>Disaster recovery from Openstack to AWS public cloud
![](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/jacket/images/testcases7.PNG)
- **Objective**
 - Verify that it can do disaster recovery from Openstack to AWS public cloud
- **Prerequisites**
 - System in normal state
 - Tenant A has been created in the system
 - The image of etherpad has been registered in the system, and associated with corresponding images on AWS
 - Etherpad vm has been created in Openstack cloud, and the type of hybrid volume has been created and attached to it, a floating ip IP_1 has been associated with it
 - The backup volume has been created
- **Test Procedure**
 - Use testuser login portal, in tenant A, login and edit etherpad through the floating ip IP_1. Then stop the etherpad, try to visit the etherpad website through the floating ip
 - Select the most recent backup point to restore data to the AWS public cloud
 - Wait for the backup etherpad recoveryed, the volume has been attached, visit the emall website
- **Expected Result**
 - The etherapd website cannot be accessed
 - Recovery Volume has been created, recovery vm has been created
 - The etherpad web page can be successfully visited with edited content

### <a name="dr2"/>Disaster recovery from AWS to Openstack private cloud
![](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/jacket/images/testcases8.PNG)
- **Objective**
 - Verify that it can do disaster recovery from AWS to Openstack private cloud
- **Prerequisites**
 - System in normal state
 - Tenant A has been created in the system
 - The image of etherpad has been registered in the system, and associated with corresponding images on AWS
 - Etherpad vm has been created in AWS public cloud, and the type of hybrid volume has been created and attached to it, a floating ip IP_1 has been associated with it
 - The backup volume has been created
- **Test Procedure**
 - Use testuser login portal, in tenant A, login and edit etherpad through the floating ip IP_1. Then stop the etherpad, try to visit the etherpad website through the floating ip
 - Select the most recent backup point to restore data to the AWS public cloud
 - Wait for the backup etherpad recoveryed, the volume has been attached, visit the emall website
- **Expected Result**
 - The etherapd website cannot be accessed
 - Recovery Volume has been created, recovery vm has been created
 - The etherpad web page can be successfully visited with edited content

## <a name="da"/>Docker application deployment between the clouds
### <a name="da1"/>Docker application deployment
![](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/jacket/images/testcases9.PNG)
- **Objective**
 - Verify that it can deploy the docker application between the clouds
- **Prerequisites**
 - System in normal state
 - Tenant A has been created in the system
 - In the tenant A, Kubernetes environment has been deployed, with a Kubernetes Cluster, multiple Kubernetes Pod(eg, three), wordpress docker application has been registered to the system
- **Test Procedure**
 - Use testuser login portal, in tenant A, add multiple wordpress docker application to the environment, and deploy it
 - After the deployment, visit the wordpress docker application
- **Expected Result**
 - Docker application has been deployed successfully
 - Wordpress docker application runs normal