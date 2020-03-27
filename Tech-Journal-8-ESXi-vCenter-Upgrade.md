### Upgrade ESXi / vCenter to latest version

To upgrade vCenter to the latest version available, first access vCenter through the Appliance Management interface.  This interface provides backend settings for vCenter configuration and maintenance.  Additionally, it also leverages root access via username/password initially created during install.  

1. Navigate to the vCenter Admin / Appliance Management interface by accessing your address on port 5480
2. Check for updates by clicking on "Update" on the left of the page
3. On the update page, click "Check for Update - Mount CD / Leverage Web"
4. Stage and install the latest available update
    - Stage is the download process, stage and install downloads and installs update
5. Upgrade process will begin - vCenter will be down for up to 3 hours

To upgrade ESXi to the latest version, after vCenter is finished upgrading, download the latest update through the ESXi bundle package from VMware.  

1. Upload downloaded .Zip bundle package to ESXi datastore for easy access, or download directly from VMware.
2. Access ESXi server by SSH 
3. Through SSH, run the command to download and update latest package
   - "esxcli software profile update -p PatchName -d PathToDatastoreOrWeb"
   - Optionally direct download from VMware using command - "esxcli software sources profile list -d https://hostupdate.vmware.com/software/VUM/PRODUCTION/main/vmw-depot-index.xml | grep -i ESXi-6.7.0-2019"
4. Reboot if prompted