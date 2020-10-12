**Configuring centOS**
* Set the centOS system with the following configurations via `nmtui`:
  * `sudo nmtui`
  * <img width="501" alt="Screen Shot 2020-10-07 at 2 59 50 PM" src="https://user-images.githubusercontent.com/56193455/95693805-37288a80-0bfc-11eb-9d54-4cac6f7fb445.png">
  * Change the hostame to `fog`
  * Save, exit, then reboot

**Configuring Windows Server for FOG**
* Go to the DNS Manager to add an A record for the centOS system:
  * <img width="534" alt="Screen Shot 2020-10-11 at 8 15 55 PM" src="https://user-images.githubusercontent.com/56193455/95696364-c6d43600-0c08-11eb-9c39-1c24c3c8150b.png">
* Then go to the DHCP Manager, then Server Options under IPv4 to add the following policies:
  * <img width="657" alt="Screen Shot 2020-10-11 at 9 32 20 PM" src="https://user-images.githubusercontent.com/56193455/95696578-b1abd700-0c09-11eb-85f8-6627ea5f87cd.png">

**Installing FOG**


**Setting-up FOG**