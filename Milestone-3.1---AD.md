(Page in Progress)

### Windows Server Sysprep
**Set-Up to Create**
* Open `datastore2-super8` and select _Datastore Browser_
* Making sure you are in the _isos_ directory, select _Upload_ to upload files
  * Navigate to `\\foster-synology.cyber.local\480-SHARE\isos`
  * Upload the .iso files for Windows Server
* Close the Datastore Browser when finished

**Creating the VM**
* Select the _Virtual Machine_ tab on the side
* Select _Create/Register VM_
  * Leave the default selection then press Next
  * Select a name and guest OS
    * Name the new VM `server-2019-gui`
    * Switch the Compatability to ESXi 6.5
    * Select Windows for the Guest OS family
    * Select Windows Server 2016 or later (64-bit) for the Guest OS version
    * Press Next
  * Select `datastore2-super8` as the Storage, then press Next
  * Customize the Settings to match this:    
    <img width="794" alt="Screen Shot 2020-09-24 at 7 32 50 AM" src="https://user-images.githubusercontent.com/56193455/94139971-8e76de80-fe38-11ea-9a33-86716b63c075.png">
    > Make sure to change the Disk Provisioning for the Hard Disk to Thin Provisioning   
    and Select vyOS for the Datastore ISO file
  * Review the configurations then press Finish



***

### AD Configuration
**Set-Up Server**

**Install Active Directory**

**Install DHCP**

**Configure Active Directory**

**Configure DHCP**



***

### Remmina
**Installing Remmina on xubuntu-wan**
* On xubuntu-wan, open the terminal
* Type in the following commands:
  * `sudo apt-add-repository ppa:remmina-ppa-team/remmina-next`
  * `sudo apt update`
  * `sudo apt install remmina remmina-plugin-rdp remmina-plugin-secret`

**Configuring Remmina for dc**



***

### Milestone Completion
[Completed Milestone Demonstration](https://drive.google.com/file/d/16HZfSK3XsYcbULbcZFNjrflZDB8aIzyc/view?usp=sharing)

