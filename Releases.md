# Release 20-03-13
_**Planned Release Date: 13. Mar. 2020**_
### New Features
#### Local Admin Group
There is a new Group in desktop.studio: Local Admin. Members of this groups are automatically assigned local Administrator rights on the virtual Machines in the respective Farm. This Feature is applies only to new virtual Machines.
#### App Streaming
In Addition to Desktop Streaming, the Streaming of individual Applications is now possible as well. Please contact desktop.studio Support if you want to know which packaged Applications are ready for Application Streaming.
#### New VM Status
There is a new VM Status. During the start and stop Phase on Azure the VM can switch to the "update" stage where it can remain for several minutes. desktop.studio now reflects this stage to keep the user up to date of what is happening on Azure.
#### Automatic cluster connection
Ansys Clusters can now be connected to an individual Master Machine through one click.
## Action needed by customer
None

### Bug Fixes
#### Timezone
The Timezone should now reflect the settings made in desktop.studio

# Release 20-02-15
_**Planned Release Date: 15. Feb. 2020**_
### New Features
#### Completly revised Application Deployment
The Application deployment has been completely revised. It is now includes the following features
* Support for Linux and Windows
* Definition of installation Parameters like license server etc. is now possible on global and on VM level
* Besides the public packed Applications provided by desktop.studio, every customer can now have his own packaged applications uploaded and made available only for him.
### User Centric instances
With this Feature, Farm Templates can be defined. A VM template can optionally be assigned to the Farm Template. For every user who is assigned to a such a Farm Template, an own Farm is created and if defined, a VM is created within said Farm. This enables easy administration of User centered Farms where every user has his own farm with his own vms. 
### Direct connection through VPN
While estabishing the RDP connection, desktop.studio now automatically detects whether the Azure VM is accessible through its private Address.
## Action needed by customer
None

# Older Releases
For information about older releases, please contact support@desktop.studio