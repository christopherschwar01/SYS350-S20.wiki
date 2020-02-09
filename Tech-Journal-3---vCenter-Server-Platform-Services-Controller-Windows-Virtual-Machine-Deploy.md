### Install and configure an instance of vCenter Server and Platform Services Controller on a Windows virtual machine. 

As an alternative method for deploying and installing the vCenter Server appliance, you can choose to install the appliance on a hosted Windows virtual machine.  

Your Windows virtual machine must meet the vCenter system requirements to install successfully.  The virtual machine will serve as the access point for the vCenter Server which will be accessible from outside the virtual machine.  Make sure the virtual machine and the host are on the same network to enable access to the appliance.  

* Download vCenter Server Installer for Windows
* Prep vCenter Server Databases for Install
  *  Use the Embedded PostgreSQL database for the vCenter Server install.  
  *  Synchronize Clocks and Time Server on vSphere local network
* Install vCenter Server for Windows
  *  Select vCenter Server and Embedded Platform Services Controller
  *  Configure network information for the virtual machine server
  *  Configure Single Sign-On domain settings
  * Configure vCenter Server service account - use Windows Local System account
  * Select embedded database
* Access vCenter server by entering the virtual machine's IP information 