### Alternative methods for deploying ESXi server host profiles.

Host profiles can be deployed using many different methods.  These can include duplicating a host profile, copying settings from an existing host to a new profile, and auto deploy of profiles to a group of hosts.  

- Duplication of a host profile involves generating a new copy of a host profile originating from an existing host.  The profile of the new host will match in compliance with the existing host.      
- Copying settings from a host is the process of creating a new host profile by referencing a specified host's configuration.  When creating a copy of a host, incremental settings can be applied to ensure the profiles are updated and meet compliance.  
- vSphere Auto Deploy provides a way to automate the deployment and compliance of host profiles.  Profile automation is an easier way to manage a group of host profiles for a cluster on a network.    