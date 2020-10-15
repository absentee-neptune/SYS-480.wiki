**Creating xubuntu Fog Capture Target**
* From the `xubuntu.20.04.base` VM, create a Full Clone
  * Name it `xubuntu-fog-capture-target`
  * Use the following Settings:
    * <img width="806" alt="Screen Shot 2020-10-15 at 6 38 37 PM" src="https://user-images.githubusercontent.com/56193455/96193218-b75d3180-0f15-11eb-8f9d-792f3f3df178.png">
* Then go to VM Options in the Settings and activate the Force BIOS setup
  * <img width="749" alt="Screen Shot 2020-10-15 at 6 41 16 PM" src="https://user-images.githubusercontent.com/56193455/96193392-115df700-0f16-11eb-851f-1e67aac753ce.png">

**Creating an Image in FOG**
* On the Navigation Bar in the FOG Dashboard, select `Images`
* On the sidebar select `Create New Image`
  * Use the following Settings:
    * <img width="849" alt="Screen Shot 2020-10-15 at 6 46 22 PM" src="https://user-images.githubusercontent.com/56193455/96193731-d60ff800-0f16-11eb-9019-f10c2b8f3777.png">

**Capturing an Image**
* Start `xubuntu-fog-capture-target` and open the Console
* When loaded it SHOULD go straight to the BIOS menu
* Navigate to the `Boot` menu
  * Move the `Network Boot from VMware VMXNET3` item to the top of the list
* Hit `F10` to Save and Exit
* When the VM restarts it should boot to DHCP
* When the FOG menu shows up QUICKLY move down the selection so no automatic stuff happens
  * Select `Quick Registration and Inventory`
* When this is done it will reboot back to DHCP to the FOG menu
  * When this occurs turn off the VM
* Navigate back to the FOG Dashboard and select `Hosts`
  * On the sidebar select `List All Hosts`, you should see a new entry
* Select the entry and update the Host Image to `xubuntu.20.04-f20`
* On the Navigation Bar in the FOG Dashboard, select `Tasks`
  * On the sidebar select `List All Hosts`, you should see an entry
  * Select the Orange Icon on the Entry:
    * <img width="694" alt="Screen Shot 2020-10-15 at 7 02 00 PM" src="https://user-images.githubusercontent.com/56193455/96194750-0e183a80-0f19-11eb-9110-dfaef468ec9f.png">
  

