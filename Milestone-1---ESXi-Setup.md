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
* Select the Storage tab on the side
  * Rename `datastore1` to `datastore1-super8`
  * Select _New Datastore_
    * Leave the default selection then press Next
    * Name the new datastore `datastore2-super8`, then press Next
    * Leave the default selection then press Next
    * Review the configurations then press Finish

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

**Creating Port Groups**
* Switch to the _Port groups_ tab
* Select _Add port group_
  * Name it `480-WAN`
  * Tie it to the `480-WAN` vSwitch, then press Add
* Do the same creating the `480-LAN` port group, tieing it to the `480-LAN` vSwitch

**Creating a Virtual Machine**
* 

### Xubuntu-WAN and vyOS Configuration
> GOALS: Configure vyOS and deploy a WAN based Virtual Machine (xubuntu-wan)

### Milestone Completion