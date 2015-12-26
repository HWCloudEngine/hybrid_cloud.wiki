# Networking between OpenStack Private Cloud and Hybrid Cloud

![1](http://d3.freep.cn/3tb_151225160502aqtt558034.png)

# Suggest Solution

## How to Install VPN Gateway in OpenStack Private Cloud

We need offer an VPN gateway image which is qcow2 format.

First, we need hybrid-cloud manager create three networks:
* API: This network can access the OpenStack private cloud API.
* Data: This network can access the OpenStack private cloud Data(tunnel).
* Ext: This network need be added to a vRouter as the VPN gateway VM's VPN tunnel network.

Second, hybrid-cloud manager need create a VPN gateway VM using the image with 3 vNics(when API and external network is one network, we just need 2 vNics), and add a floating-ip for the VON gateway VM's external vNic.

Last, hybrid-cloud manager can add the private cloud using the hybrid-cloud's "Add Cloud" feature.

## The Parameters Offered When Adding the OpenStack Private Cloud?

When hybrid-cloud manager add the OpenStack private cloud, the following parameters are need:

|Parameter|Type|Description|
|:--|:--|:--
|VPN Public IP||
|VPN Private IP/Subntet||
|AZ||

## Which Configuations Modified?

### 

