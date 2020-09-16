**My Network Assignments**:
* _Hypervisor_: `super8`
* _IPMI_: `192.168.3.33`
* _ESXi_: `192.168.3.18`
* _vyos-480x eth0_: `192.168.3.48`
* _vyos-480x eth1_: `10.0.17.2`
* _xubuntu-wan_: `10.0.17.100`

***

### IPMI and ESXi Configuration
**Accessing the SuperMicro server over IPMI** 
* Navigate to the login screen by inputting `https://super-ipmi8.cyber.local` in the browser
  * Proceed even though the connection is not private
  * Input credentials and login

**Installing ESXi HyperVisor**
* When logged in, under the tab Virtual Media select CD-ROM Image
* Pull up File Explorer to navigate to the `\\foster-synology.cyber.local` share host Devin created
  * Input the foster-synology credentials to continue
  * Proceed through the 480-SHARE and select the VMware-VMvisor-Installer iso file and copy the path
* Back in the CD-ROM Image menu input the appropriate information into the text boxes
  * Don't forget to add .iso at the end of the path file
  * Save and then mount the image
* Under the tab Remote Control select iKVM/HTML5
  * Select the link to launch it
* When launched this screen should pop up:
* Under the Power Control tab select Set Power Reset to restart the server
  * When prompted press `F11` on the virtual keyboard to invoke the Boot Menu
* Under the boot device menu select the _Virtual CDROM_ option to launch the ESXi installer on the server
  * When loaded press `enter` then press `F11` on the virtual keyboard to continue through the installer
  * A prompt will pop up to select a disk to install ESXi on, select the Micron disk then continue
  * When prompted, then select to Install ESXi and overwrite the VMFS datastore, and continue
  * When prompted create a root password, then continue
  * Finally press `F11` on the virtual keyboard to install

**Configuring ESXi Hypervisor Network Settings**
* When the server has fully restarted select `F2` on the virtual keyboard and enter the root password
* Select the _Configure Management Network_ option
  * Select the _IPv4 Configuration_ option
    * Switch the setting to Static IP and set the appropriate IPv4 Address, then press `Enter`
  * Then select the _DNS Configuration_ option
    * The DNS servers are automatically picked up
    * Change the hostname to `super8`, then press `Enter`
* Press `Esc` to exit the _Configure Management Network_ menu and press `Y` to apply the changes and restart the network

**Logging in and Setting up VMware ESXi**
* On a new tab in the browser navigate to `https://super8.cyber.local`
  * Proceed even though the connection is not private
  * Input ESXi root credentials and login
<img width="1156" alt="Screen Shot 2020-09-13 at 8 53 14 PM" src="https://user-images.githubusercontent.com/56193455/93033214-47504880-f603-11ea-8a25-29d71718ce65.png">

* Select the Storage tab on the side
  * Rename `datastore1` to `datastore1-super8`
  * Select _New Datastore_
    * Leave the default selection then press Next
    * Name the new datastore `datastore2-super8`, then press Next
    * Leave the default selection then press Next
    * Review the configurations then press Finish
<img width="801" alt="Screen Shot 2020-09-13 at 8 56 26 PM" src="https://user-images.githubusercontent.com/56193455/93033848-fe4dc380-f605-11ea-9724-0fb12ea7df80.png">

***

### ISO, vSwitch, Port Groups, and VM Creation
**Setting up `datastore2-super8`**
* Open `datastore2-super8` and select _Datastore Browser_
* Create a Directory and name it _isos_
* Making sure you are in the _isos_ directory, select _Upload_ to upload files
  * Navigate to `\\foster-synology.cyber.local\480-SHARE\isos`
  * Upload the .iso files for vyOS and Xubuntu
* Close the Datastore Browser when finished

**Creating vSwitches**
* Select the Network tab on the side, then select _Virtual Switches_
* Select _Add standard virtual switch_
  * Name it `480-WAN`
  * Delete the Uplink, then press Add
* Do the same creating the `480-LAN` vSwitch
<img width="889" alt="Screen Shot 2020-09-13 at 9 00 52 PM" src="https://user-images.githubusercontent.com/56193455/93033445-4a980400-f604-11ea-971b-0957c68c9d0c.png">

**Creating Port Groups**
* Switch to the _Port groups_ tab
* Select _Add port group_
  * Name it `480-WAN`
  * Tie it to the `480-WAN` vSwitch, then press Add
* Do the same creating the `480-LAN` port group, tieing it to the `480-LAN` vSwitch
<img width="790" alt="Screen Shot 2020-09-13 at 8 57 45 PM" src="https://user-images.githubusercontent.com/56193455/93033403-22100a00-f604-11ea-82fd-4a62c59d1ed8.png">

**Creating a Virtual Machine**
* Select the _Virtual Machine_ tab on the side
* Select _Create/Register VM_
  * Leave the default selection then press Next
  * Select a name and guest OS
    * Name the new VM `480-fw8`
    * Switch the Compatability to ESXi 6.5
    * Select Linux for the Guest OS family
    * Select Debian GNU/Linux 10 (64-bit) for the Guest OS version
    * Press Next
  * Select `datastore2-super8` as the Storage, then press Next
  * Customize the Settings to match this:    
    <img width="684" alt="Screen Shot 2020-09-13 at 8 43 19 PM" src="https://user-images.githubusercontent.com/56193455/93032914-fa1fa700-f601-11ea-8cad-59648aff43bc.png">
    > Make sure to change the Disk Provisioning for the Hard Disk to Thin Provisioning   
    and Select vyOS for the Datastore ISO file
  * Review the configurations then press Finish
<img width="1000" alt="Screen Shot 2020-09-13 at 9 25 42 PM" src="https://user-images.githubusercontent.com/56193455/93034346-c2b3f900-f607-11ea-9240-62a0a24b1a2b.png">

**Initial vyOS Configuration**
* Power on the VM and open it
  * Pick the first option when the main screen pops up to install vyOS
* After it is completed the login option should appear
  * Both default username and password is `vyos`
  * The password will be changed
* When logged in type: `install image`
  * Pick the defaults throughout
  * Choose a strong password
  * After the installation is completed type: `reboot` to restart the machine   
<img width="1017" alt="Screen Shot 2020-09-15 at 2 25 06 PM" src="https://user-images.githubusercontent.com/56193455/93260317-36bce100-f76f-11ea-9a74-b976384e13e3.png">

**Configuring vyOS to a State to be Cloned**
* Log back in when the VM has restarted
* Delete the hw-id of eth0, eth1, and eth2, using the following commands:
  * `configure`
  * `delete interfaces ethernet eth0 hw-id`
  * `delete interfaces ethernet eth1 hw-id`
  * `delete interfaces ethernet eth2 hw-id`
  * `commit`
  * `save`
* Set eth0 to be DHCP, use the following commands:
  * `set interfaces ethernet eth0 address dhcp`
  * `commit`
  * `save`
* Power down the VM then take a Base snapshot

***

### Xubuntu-WAN and vyOS Configuration
**Configure vyOS Network**
* Power on the machine and login
* Set eth0 to a Static IP Address, use the following commands:
  * `configure`
  * `delete interfaces ethernet eth0 address`
  * `set interfaces ethernet eth0 address 192.168.3.48/24`
  * `commit`
  * `save`
* Set eth1 to a Static IP Address, use the following commands:
  * `set interfaces ethernet eth1 address 10.0.17.2/24`
  * `commit`
  * `save`
* Set system gateway address, use the following commands:
  * `set protocols static route 0.0.0.0/0 next-hop 192.168.3.250`
  * `commit`
  * `save`
* Set DNS Servers, use the following commands:
  * `set system name-server 192.168.4.4`
  * `set system name-server 192.168.4.5`
  * `commit`
  * `save`
* Set NAT Source address, use the following commands:
  * `set nat source rule 1 outbound-interface eth0`
  * `set nat source rule 1 source address 10.0.17.0/24`
  * `set nat source rule 1 translation address masquerade`
  * `commit`
  * `save`
* Set DNS listener, use the following commands:
  * `set service dns forwarding allow-from 10.0.17.0/24`
  * `set service dns forwarding listen-address 10.0.17.2`
  * `commit`
  * `save`
* Power down the VM

**Creating xubuntu-wan VM**
* Select the _Virtual Machine_ tab on the side
* Select _Create/Register VM_
  * Leave the default selection then press Next
  * Select a name and guest OS
    * Name the new VM `xubuntu-wan`
    * Switch the Compatability to ESXi 6.5
    * Select Linux for the Guest OS family
    * Select Ubuntu Linux (64-bit) for the Guest OS version
    * Press Next
  * Select `datastore2-super8` as the Storage, then press Next
  * Customize the Settings to match this:    
    <img width="679" alt="Screen Shot 2020-09-15 at 4 13 53 PM" src="https://user-images.githubusercontent.com/56193455/93260246-1db43000-f76f-11ea-8165-f27bbd7a6fee.png">
    > Make sure to change the Disk Provisioning for the Hard Disk to Thin Provisioning   
    and Select vyOS for the Datastore ISO file
  * Review the configurations then press Finish   
<img width="941" alt="Screen Shot 2020-09-15 at 4 20 18 PM" src="https://user-images.githubusercontent.com/56193455/93260464-708de780-f76f-11ea-8f01-dee317fcbbfb.png">

**Installing and Configuring Xubuntu**
* While installing use the default settings
* Log in when the installation has finally completed and the VM has restarted   
<img width="801" alt="Screen Shot 2020-09-15 at 8 24 35 PM" src="https://user-images.githubusercontent.com/56193455/93279110-6b8f5f00-f794-11ea-80ee-5751241e08f2.png">

**Configuring xubuntu-wan to a State to be Cloned**
* When logged in open the terminal
* Install git
  * In the terminal type `sudo apt-get install git`
* Clone from GitHub repository
  * In the terminal type `git clone https://github.com/gmcyber/480share`
  * Then navigate to it
* Run ubuntu-sealer.sh
  * `chmod +x ubuntu-sealer.sh`
  * `./ubuntu-sealer.sh`
* When finished:
  * `cd ..`
  * `rm -rf 480share/`
  * `shutdown -h now`
* When completely shutdown, take a Base Snapshot of the VM

**Configure xubuntu-wan Network**
* Change the network adapter setting from VM Network to 480-WAN
* Power on xubuntu-wan, and log in
* Change the network settings to the following, then save:    
<img width="801" alt="Screen Shot 2020-09-15 at 8 44 07 PM" src="https://user-images.githubusercontent.com/56193455/93279139-7ba73e80-f794-11ea-996c-3a1390e0946c.png">

***

### Milestone Completion
[Completed Milestone Demonstration](https://drive.google.com/file/d/1HdA2sH50wxk-ry1u-4IKVdNX9y2imaOO/view)
