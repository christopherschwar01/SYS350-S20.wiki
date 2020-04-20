## ADCS
This role is installed on your domain controller to manage and issue/revoke certificates for your domain services.  A Managed Service Account is required to install this role.  

### Install ADCS Role
- Open Server Manager - Click Manage > Add Roles and Features
- Click Next - "Role-based or feature-based installation"
- Select appropriate server from pool
- Check Active Directory Certificate Services (include management tools)
- Check Certification Authority on the role-services page
- Install

### Configure ADCS
- Specify enterprise admin credentials
- Check "Certificate Authority"
- Enterprise CA
- Root CA
- Create new private key
- Select RSA#Microsoft Software Key Storage Provider length 2048 SHA256
- Leave all additional defaults and click Configure

