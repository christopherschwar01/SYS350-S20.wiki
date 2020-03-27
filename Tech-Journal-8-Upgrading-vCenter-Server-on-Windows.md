### Upgrade vCenter Server on Windows from 6.5 to 6.7

Upgrading vCenter Server on Windows involves the following steps:

1. Download latest available version of vCenter Server for Windows ISO and extract the file locally or mount as a drive.
2. Double-click "autorun.exe" to start the installer
3. Select vCenter Server for Windows and click Install
   - Checks will be run to discover Single Sign-On settings and potential conflicts
4. Review Welcome page and accept license agreement
5. Enter credentials for administrator
   - If using Single Sign-On, enter administrator@vsphere.local credentials 
6. Configure ports - ports in use by vCenter Server and Platform Services Controller are preserved
7. Configure install, data, and export data directories, then click Next
8. Review summary page
9. Click Finish
10. Reboot