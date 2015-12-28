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
|VPN Public IP|String|VPN Gateway's public IP
|VPN Private API IP|String|VPN Gateway's API private IP
|VPN Private API Subntet|String|VPN Gateway's subnet for VPN tunnel
|VPN Private Data IP|String|VPN Gateway's Data private IP
|VPN Private Data Subnet|String|VPN Gateway's Data private subnet for VPN tunnel
|Domain|String|OpenStack private cloud's domain
|URL|String|OpenStack management url
|AZ|String|OpenStack private cloud's avaiability zone

## Which Configuations Modified?

If we want to use the big layer 2 accross clouds, we need to modify the following configuations.

### Neutron Server

We need modify the configuation of neutron-server to use the cascaded-population.

### Route Rule

We need to add the source route rule for the Data plane, add the default route rule to the VPN gateway.