### vCenter Deploying Host Profiles


Host profiles are used to manage and create configuration profiles across a large cluster of environments.  

Benefits of using host profiles include:
- Shared configurations
- Faster deployment and changes to hosts
- Track changes and host compliance
- Update settings such as root passwords, syslog servers, and networking

ESXi servers can be controlled via SSH access.  For troubleshooting purposes, the application "esxtop" can be used to monitor resource usage and detect any abnormalities in the environment.  

In order to create a new host profile, open the vSphere Client shortcut page and access the host profiles page.  After opening the host profiles page, you can create a new profile to deploy.  Editing the host profile will allow you to change default configurations.  For example, you can change settings such as:

- CPU Performance 
- Logging settings for syslog server
- NTP Time Server configurations
- Various network configurations including ports and failure detection

To deploy a host profile, after saving configured settings, apply your host profile to the specified ESXi server. Attach the new host profile to your ESXi server.  After attaching the server to the appropriate host profile, check for profile compliance.  If there are any configuration changes required, you can remediate these changes to the target ESXi server, in order to ensure compliance with the host profile.   