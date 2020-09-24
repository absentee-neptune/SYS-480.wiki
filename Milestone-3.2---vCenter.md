(Page in Progress)

### Installing vCenter
**Prepping for Installation**
* Make sure xubuntu-wan is turned off
* Open datastore2-super8 and select Datastore Browser
  * Create a Directory and name it _vmware_
  * Making sure you are in the vmware directory, select Upload 
  * Navigate to `\\foster-synology.cyber.local\480-SHARE\`
  * Upload the installation file for vCenter
* Close the Datastore Browser when finished
* Navigate to the settings of xubuntu-wan
  * Change the Datastore ISO File to the Center file
  * make sure to disconnect, then reconnect the CD drive
* Start xubuntu-wan

**Install vCenter through xubuntu-wan**
* On the command terminal, navigate to the installation file with the following command:
  * `cd /media/brianna/WMware\ VCSA/vcsa-ui-installer/lin64`
* Install vCenter with the following command:
  * `./installer`


***

### Configuring vCenter
**Adding a Datastore**
* Right-click on the domain name and click `New Datastore`
* Name it `480-brianna`
* Press Ok

**Adding a Host**
* Right-click on the datastore and click `Add Host`
  * Enter the Hostname is `super8.cyber.local`
  * Enter the username and password of the server
  * Continue through the defaults until finished

***

### Milestone Completion
[Completed Milestone Demonstration](https://drive.google.com/file/d/1vdfKoboLzaizgQbG5d9tJYdAoXpx3LsS/view?usp=sharing)