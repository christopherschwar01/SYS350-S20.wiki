### Shared Storage 

To configure a software iSCSI controller for shared storage, navigate to:
- Storage
- Storage drive name (SYS350-02-ESX.cyber.local)
- Adapters tab
- Add iSCSI storage software adapter

To configure shared storage options and add shared storage drives:
- Navigate to the shared storage drive
- Navigate to the Adapters tab and click Configure iSCSI
- In the Configure iSCSI window click "Add static target" under Static Targets
- Input the specified IP/IQN numbers of the shared drives and the IP addresses

Create a new datastore under the storage drive window
- Navigate to the "Datastores" tab
- Click "Add datastore"
- Specify the storage capacity and drive name
- Name the data store according to group "SYS350-LUN02"
- Verify functionality by browsing to datastore and creating content

Add the cyber shared datastore 
- Navigate to the VM Datacenter
- Verify the correct IQN number and IP address are entered under Static Targets
- Select the specified "SYS350-LUN-SHARED" drive 

