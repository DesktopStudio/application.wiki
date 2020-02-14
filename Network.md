## General
desktop.studio recommends to make sure, that there are no IP overlaps between the virtual Networks on Azure and the local Networks. This because it causes problems as soon as a Site to Site VPN is needed.
It is recommended to use at least a 23 bit virtual network and to reserve some subnets for special purposes like Site to Site VPNs.

## Security
In order to limit the access to the virtual Machines running on Azure, they are protected by VM based Network Security Groups. For every connect request received through desktop.studio, a temporary exception is created based on the clients public IP address. There is the possibility to make permantent exceptions for the public IP addresses of the local Offices.
![](https://www.lucidchart.com/publicSegments/view/d4e731c1-95aa-41c1-bb9b-cb6e11c34691/image.png)

## Proxy
Remote Desktop connections to the virtual machines running on Azure should be excluded from any proxy. As described under Security, for every connection request through desktop.studio, a network security rule is created based on the clients public IP. This public IP Address is determined by the backend through the request it receives from the frontend running on the users Machine. Therefore the desktop.studio Backend IP Addresses need to be excluded from the proxy as well.

## Site to Site VPN
There are many Use Cases where the Machines running on Azure need to access local resources like license Servers or Storage Accounts. For these cases it makes sense to create a VPN tunnel between the local datacenter and the virtual Network on Azure.

## Connection via private IP
If a VPN tunnel between the client's location and the Azure virtual Network is present, desktop.studio establishes a direct RDP session to the VMs private IP address.

![](https://www.lucidchart.com/publicSegments/view/4defbacb-f6f7-453a-aec4-0ba78a707526/image.png)