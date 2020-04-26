## Active Directory Decommission Process

**Adjust Domain Join Permissions / Schema Modifications**
- Create a new AD group labeled "Help Desk" and make it a non-privileged member
- Delegate appropriate permissions to allow this group in particular to join domains and reset passwords.  Complete this at the top level of the domain.
- Remove the ability for a domain user to join a domain by modifying the schema for "ms-DS-MachineAccountQuota" = 0.

**Process Decommission of AD Domain and Services**
- Backup the CA database to a folder using the command "certutil -backup C:\cabackup"
- Revoke all issued certificates in the Certificate Authority manager.  You should see all your certificates move from "Issued Certificates" folder to "Revoked Certificates" folder.
- Uninstall ADCS role
- Uninstall ADDS role
   - This will promote the domain decommission process