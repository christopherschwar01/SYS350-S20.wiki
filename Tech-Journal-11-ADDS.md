### ADDS Refresh Lab

## Deploying ADDS Role in Windows Server

- The deployment of the AD DS role turns the Windows Server into a Domain Controller
   - Server Core cannot be used to deploy a new domain or forest
- Add the ADDS role through the Server Manager 
   - AD cannot function without the use of a DNS server, therefore the first domain controller within a new domain will also function as a DNS server.  AD relies on SRV records to function.
   - Open Server Manager > Right-click on Roles and select Add Role
   - Choose AD DS and follow wizard

## Requirements before deployment
- Windows Server install
- Administrative-level access to that server
- Specify a domain name (should be different from external domain)
- Specify NetBIOS name
- Specify functional level
- Specify Administrative password and AD restore password

## Promote server to DC
- Set domain admin password
- Create domain admin level account for yourself and others
- Rename/disable default admin account

## Post-AD deployment tasks
- Create new Organizational Units (OUs) for Users, Groups, Computers and Servers
- Create OU for Admin Accounts, Service Accounts and Retired Accounts
- Create Domain OU hierarchy
- Change default container where computers are placed when joined
- Prevent non-admins from joining computers to domain


## Load-Balance FSMO Roles between two DC controllers
- Schema Master placed on DC01
- Domain Naming Master placed on DC01
- Primary Domain Controller (PDC) placed on DC01
- RID Master placed on ADFS
- Infrastructure Master placed on ADFS

## VMware Affinity Host Rules
- Place each DC VM on separate host 
- Create VM/Host Rule in VM Cluster to specify 2 virtual machines which cannot run on the same host
- Implement rule 