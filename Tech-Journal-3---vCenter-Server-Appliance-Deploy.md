### vCenter Installation and Configuration

1. Deploy vCenter Server Appliance 6.5 to ESXi group server
2. Download vCenter Server Appliance Installer
3. Install Client Integration Plug-In
* Deploy the vCenter Server Appliance with Embedded Platform Services Controller 
  * Specify the ESXi Server IP address to connect to 
  * Enter login information for admin account on ESXi server
  * Enter vCenter Server Appliance name to configure virtual machine - enter root user password
  * Install vCenter Server with an embedded Platform Services Controller
  * Create a new instance of vCenter Single Sign-On domain (in this instance vsphere.local)
  * Configure appliance size - select according to hardware and virtual machine requirements
  * Select to user embedded vCenter Server database 
  * Configure appropriate network settings on the Network Settings setup page
  * Configure time settings and synchronization, enable SSH access
  * After completing the setup, you should be able to access your ESXi server from the vCenter appliance by going to your address:
     https://groupname.cyber.local
* Login with your administrator account @vsphere.local domain


