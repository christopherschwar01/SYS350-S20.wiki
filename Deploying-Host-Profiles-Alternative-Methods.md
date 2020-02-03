### Alternative methods for deploying ESXi server host profiles.

Host profiles can be deployed using many different methods within vSphere.  These can include duplicating a host profile, copying settings from a host to a new profile, and auto deploy.  

- Duplication of a host profile involves generating a new copy of a host profile originating from an existing host profile.  These settings are matched.  
- Copying settings from a host includes the process of creating a new host profile by referencing a specified host's configuration.  When creating a copy of a host, incremental settings can be applied to ensure the profiles are updated.  
- vSphere Auto Deploy provides a way to automate the deployment and compliance of host profiles.  