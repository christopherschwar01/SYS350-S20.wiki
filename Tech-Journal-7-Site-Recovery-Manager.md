## SRM - Site Recovery Manager

VMware Site Recovery Manager (SRM) is an automation program which integrates with an existing underlying replication technology to provide policy-based management, automated orchestration of recovery plans to minimize downtime in case of a disaster, and non-disruptive testing plans.

### Protection Groups and Recovery Plans
Protection groups are groups which enable the automatic protection of virtual machines associated with a specified storage policy.

Recovery plans control each step of the recovery process including the order of the power configurations, network addresses, etc.  Recovery plans include one or more protection groups.

When creating a protection group, associate the storage policy which includes the VMs that are intended to be used for this group.  Then, create a recovery plan which is associated with the recovery group containing the storage policy.  Configure the recovery plan according to the requirements associated with the site.

### Site Replication
Replications can replicate a site configuration from one site to another site.  When running a replication, the virtual machines associated will be copied from one site to another, including their power on state.

### Recovery Plan Process
When running a site recovery plan, configure a plan from the Recovery Plans tab.  Under the specified plan, choose an option to run, test, cleanup, or reprotect.  Choose the Run option to start the recovery process.  After completion, you should see the VM status replicated from one site to the other.  Each VM should be shutdown from the initial site and turned back on in the recovery site.  

To re-protect and undo changes, select the appropriate recovery plan and click on "Reprotect".  This will re-configure the recovery sites according to their previous configuration before the recovery took place.  After reprotect is finished, initialize the recovery plan to restore changes.    
