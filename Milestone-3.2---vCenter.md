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
* The installation through the UI will be done in two parts
* Part 1
  * Steps 1-3 will be the defaults
  * Step 4 is the following:    
    <img width="889" alt="Screen Shot 2020-09-24 at 2 31 52 PM" src="https://user-images.githubusercontent.com/56193455/94210539-0545c300-fe9d-11ea-9fb5-0c024d0fa133.png">
  * Steps 5-6 will be the defaults
  * For Step 7 choose `datastore1-super8` as the Datastore and select thin
  * Step 8 is the following:    
    <img width="880" alt="Screen Shot 2020-09-24 at 2 32 40 PM" src="https://user-images.githubusercontent.com/56193455/94210605-30301700-fe9d-11ea-8a1b-86a4dc377714.png">   
  * Review the configurations, then press Finish
* Part 2:
  * Steps 1 and 2 will be the defaults
  * For Step 3, create a new SSO Domain with the following:
    <img width="843" alt="Screen Shot 2020-09-24 at 2 45 34 PM" src="https://user-images.githubusercontent.com/56193455/94211088-7df94f00-fe9e-11ea-943f-c9198256213e.png">
  * Unjoin the customer expeience program on Step 4
  * Review the configurations, then press Finish
* When done installing, navigate to the vCenter server    
    <img width="571" alt="Screen Shot 2020-09-24 at 2 58 36 PM" src="https://user-images.githubusercontent.com/56193455/94211285-0546c280-fe9f-11ea-8159-b9125a5145e2.png">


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