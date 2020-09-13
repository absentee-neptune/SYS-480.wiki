**My Network Assignments**:
* _Hypervisor_: super8
* _IPMI_: 192.168.3.33
* _ESXi_: 192.168.3.18
* _vyos-480x eth0_: 192.168.3.48
* _vyos-480x eth1_: 10.0.17.2
* _xubuntu-wan_: 10.0.17.100

***

### IPMI and ESXi Configuration
Accessing the SuperMicro server over IPMI 
* Navigate to the login screen by inputting _https://super-ipmi8.cyber.local_ in the browser
  * Proceed even though the connection is not private
  * Input credentials and login

Installing ESXi HyperVisor
* When logged in, under the tab Virtual Media select CD-ROM Image
* In File Explorer navigate to the _foster-synology.cyber.local_ share Devin created
  * Input the foster-synology credentials to continue
  * 


### ISO, vSwitch, Portgroup, and VM Creation
> GOALS: Configure Routing, Virtual WAN and LAN, and Install a Management VM

### Xubuntu-WAN and vyOS Configuration
> GOALS: Configure vyOS and deploy a WAN based Virtual Machine (xubuntu-wan)

### Milestone Completion