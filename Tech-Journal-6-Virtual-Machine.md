### Virtual Machine 

Create Windows Server Template VM with VMware Tools installed and upload to the datastore
- Generate VM customization spec which changes the following information:
 - Security ID
 - Hostname
 - IP Address
 - Owner
 - Run 2 commands upon first login
 - Apply 2 unique changes to the VM

Deploy a new virtual machine based off previously created Windows Server template.
- New VM should reflect the Windows Server template information changes 