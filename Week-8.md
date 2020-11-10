**Overview**
* Deployed and set-up a DC for blue8.local using a Windows Server 2019 Core baseline image
* Create OU's within the DC
* Deployed and set-up vanhalen using a Windows Server 2019 GUI baseline image
* Deployed and set-up two Workstations using a Windows LTSC baseline image
* Changed power settings and enable RDP on the workstations

**Issues**    
The biggest issue I had for this milestone is trying to get Chocolatey to work with Ansible. Apparently, I may have tried the windows-software.yml script I made too many times and I got locked out of chocolatey for an unknown period of time (it wouldn't tell me). So I waited and tried again. I only got a few of the packages to install but some of the others refused to. I am just happy it's not an issue with the script I made but chocolatey itself. The logs and error messages really helped.