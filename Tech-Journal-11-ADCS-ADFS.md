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

### Create Certificate Template for Workstation and Client Authentication:
- Open Control panel - Administrative Tools - Certification Authority
- Right-click Certificate Template > Manage
- Right-click Workstation Authentication > Duplicate TEmplate
- Type display name on General Tab
- Specify validity period of 2 years, and check "Publish certificate in Active Directory" and "Do not automatically reenroll if a duplicate certificate exists in Active Directory"
- Select Security tab
- Select Domain Computers - check Allow Read / Autoenroll
- Select Extensions tab
- Select Application Policies - Edit
- Click Add > Server Authentication
- Select Subject Name tab
- Check "DNS Name" and User principal name (UPN)
- Open Certification Authority window - right-click Certification Template > New > Cert template to issue
- Select previously generated new template and click Ok.

### Configure Group Policy for Automatic Certificate Enrollment:
- Open Control Panel - Administrative tools - Group Policy Management
- Right-click specified domain policy and click "Create a GPO in this domain, and Link it here..."
- Enter name "Automatic Certificate Enrollment" and click OK
- Right-click the GPO and Edit
- Under Computer Configuration > Policies > Windows Settings > Security Settings > Public Key Policies right-click Certificate Services Client - Certificate Enrollment Policy - Properties
- Under Configuration Model select Enabled
- Make sure the default is checked and click Ok
- Next, right-click Properties on Cert Service Client - Auto Enrollment
- Change Config Model to Enabled and check both boxes
-Right-click GPO and check Enforced
- Right-click OU and select Group Policy Update

### ADFS
* Install and Configure ADFS Role on ADFS domain controller with Service Account
* Generate and Import Self-Signed Certificate for ADFS - *Select larger key size to avoid TLS errors*
* Enable KDS Root Key
* Enable Device Registration
* Enable Test Sign in Page 
