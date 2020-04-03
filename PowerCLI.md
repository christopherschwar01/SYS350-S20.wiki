Chris Schwartz
SYS350
PowerCLI

Spin up a Windows 10 or Linux VM and install the PowerCLI module to it. Take a screenshot showing this has been completed.



Create a PowerCLI script that automates aspects of vSphere management. Your script may do some of the following:


#Chris Schwartz
#SYS350
#PowerCLI

#Run Get-VM command, select the values Name, and Powerstate, and export to CSV
#file "report1.csv" in current directory
Get-VM | Select Name,PowerState | Export-Csv .\report1.csv
