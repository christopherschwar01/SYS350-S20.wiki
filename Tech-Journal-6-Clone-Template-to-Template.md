### Clone a VM template from a previous template

After creating a VM template, you can choose to clone it to another template.  

To create a clone of a template, you must have the following privileges:
- Virtual machine Provisioning Clone template on source template
- Virtual machine Inventory Create from existing on folder where templates are created
- Data store Allocate space on all data stores which include templates

To clone a template, complete the following:
- Start the Clone Template to Template wizard
- On the Select a name and folder page, enter a unique template name and select data store folder, click Next
- Select a computer resource page, select a host or cluster resource for the template
- On the Select storage page, choose the data store or data store cluster in which to store virtual machine config files and all of the disks
- Complete the setup wizard
 