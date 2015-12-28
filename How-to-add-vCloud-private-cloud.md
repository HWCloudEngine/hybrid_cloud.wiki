# Networking between vCloud Private Cloud and Hybrid Cloud

![1](http://d3.freep.cn/3tb_151225160502aqtt558034.png)

# Suggest Solution

## How to Install VPN Gateway in vCloud Private Cloud

We need offer an VPN gateway image which is vCloud vApp template format.

First, we need hybrid-cloud manager create five networks:
* Management: Directly connect network. This network can access the vCloud private cloud API.
* Ext: Directly connect network. This network can be access the external Internet.
* Data: vCloud vDC network, DHCPable.
* API: vCloud vDC network, DHCPable.
* Base: vCloud vDC network, DHCPable.

Second, hybrid-cloud manager need create an vCloud Edge, and add Management&API as the external network, set the route rules.

Third, hybrid-cloud manager need create the VPN gateway VM using the image with 2 vNics, and add a DNAT association in vCloud edge for the VON gateway VM's first vNic.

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
|Domain|String|vCloud private cloud's domain
|URL|String|vCloud management url
|Org|String|Need to be managed vCloud organization
|vDC|String|Need to be managed vCloud vDC
|User|String|Access vCloud using the user
|Password|String|Access vCloud using the password


## Which Configuations Modified?

We can do the configuations by the "Add Cloud" feature automatically.