> All coding was done with Visual Studio Code
### BLUEX-LAN Networking
**Utility Functions**
* Create `utility.ps1` file
* Create a function to create a new Virtual Switch on vCenter called `BLUE8-LAN`
* Create another function to create a new Virtual Port Group on `BLUE8-LAN` called `BLUE8-LAN`
> Here is my file: [utility.ps1](https://github.com/absentee-neptune/SYS-480/blob/master/PowerCLI/utility.ps1)

**Deploying fw-blue8**
* Create a `cloner.json` file to create set data configurations for cloning a VM
  * Here is my file: [cloner.json](https://github.com/absentee-neptune/SYS-480/blob/master/PowerCLI/cloner.json)
* Update the `cloner.ps1` file to use the configuration file when cloning a VM
  * Here is my file: [cloner.ps1](https://github.com/absentee-neptune/SYS-480/blob/master/PowerCLI/cloner.ps1)
* Using the configuration file, deploy a new `vyOS` VM called `fw-blue8`

***

### fw-blueX Networking
**More Utility Functions**
* Within the `utility.ps1` file, create another function to change Network Adapter 2 of `fw-blue8` to `BLUE8-LAN`
  * Check to make sure Network Adapter 1 is connected to `480-WAN`
  * Make sure to remove Network Adapter 3 first as it is not needed
  * Also, to use the function make sure the VM is OFF
  * Here is my file: [utility.ps1](https://github.com/absentee-neptune/SYS-480/blob/master/PowerCLI/utility.ps1)
* Within the `utility.ps1` file, create another function to display the IP Address of `fw-blue8`
  * Also, to use the function, make sure the VM is ON
  * Here is my file: [utility.ps1](https://github.com/absentee-neptune/SYS-480/blob/master/PowerCLI/utility.ps1)
  
***

### vyOS Configuration with Ansible


***

### vyOS DHCP Configuration with Ansible

***

### Milestone Completion
[Milestone 6 - BLUEX Networking Demo](https://drive.google.com/file/d/1PKzn24Lx8AChE8Yybz_yO4QzDWGXU4Zk/view?usp=sharing)  
[Milestone 6 - fw-blueX Networking Demo](https://drive.google.com/file/d/13EUr1cKlbhZq18SYqqodtV9cM5GM_G_7/view?usp=sharing)  
[Milestone 6 - vyOS Ansible Playbook Demo](https://drive.google.com/file/d/1RYbCTtmufg-0KnQDOgT6eCCH68wBEgMV/view?usp=sharing)   
[Milestone 6 - vyOS DHCP Config Demo](https://drive.google.com/file/d/1iHRSJ8CYZKwHu6RR32v4G8xHcCC2IupK/view?usp=sharing)