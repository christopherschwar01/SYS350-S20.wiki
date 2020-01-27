### Install and configure an instance of vCenter Server and Platform Services Controller on a Windows virtual machine. 

Your Windows virtual machine must meet the vCenter system requirements to install successfully.

* Download vCenter Server Installer for Windows
* Prep vCenter Server Databases for Install
  *  Use the Embedded PostgreSQL database for the vCenter Server install.  
  *  Synchronize Clocks and Time Server on vSphere local network
* Install vCenter Server for Windows
  *  Select vCenter Server and Embedded Platform Services Controller
  *  Configure and enter network information for the virtual machine server
  *  Configure Single Sign-On domain
  * Configure vCenter Server service account - use Windows Local System account
  * Select embedded database
* Access vCenter server by entering the virtual machine's IP information 