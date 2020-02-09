### Clusters / Distributed Networking Lab

Clusters must have more than one nodes within each cluster.  For the second node, we will install and configure a second ESXi server with a second IP address assignment.  Refer to Tech Journal 1 for information about installing and configuring an ESXi server.  

A cluster is a group of hosts.  When adding a host to a cluster, this host now becomes part of the resources associated with that cluster.  The cluster associated with the hosts manages all resources of the attached hosts.  

To create a cluster, first verify that you have access to each node's username and password for the root account, verify each node has the same ESXi version and patch level, and know each associated IP address.

- Navigate to Home > Hosts and Clusters
- Right-click on specified data center and select New Cluster
- Enter name for new cluster
- Specify use of DRS or HA with cluster

Adding hosts to a cluster involves verifying that each host has the same ESXi version and patch level, and knowing the username and password for the root accounts associated with each host.

- Click Add in the Add Hosts card
- Under New hosts page, add hsots which are not part of the vCenter Server inventory by adding associated IP address and credential information
- Optionally check the box to use the same credentials for each host
- Click Existing hosts tab, and add hosts which are managed by the vCenter Server and which are in the same data center as cluster
- Click next until you reach the Ready to complete summary page
- Review the added hosts and click Finish
- Re-validate to re-trigger validation of hosts if hosts did not comply with profile