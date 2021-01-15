<sub>* vRealize Automation version ​​7.6.0.850</sub><br>
<sub>* The following assumes you have a working vRA environment, appropriate credentials/permissions, and necessary prerequisites. We are starting at the point of building a blueprint.</sub>



# vRA Blueprints
In our case this serves as the template to build two BIG-IP virtual machines which will be used to create an HA BIG-IP pair.
We built two (almost) identical blueprints. One blueprint for BIG-IP v15 and the other for BIG-IP version v16.

* In vRA navigate to Design > Blueprints > New
* A window with 3 tabs will appear
  * General - give the Blueprint a name. In our case we used BIGIPHAPair_v15 and BIGIPHAPair_v16. Set 
    * pic here
  * We left everything else default
* Select 'Machine Types' in the left hand column and then drag and drop two 'vSphere (vCenter) Machine' to the canvas
  * pic here
* Select one of the vSphere machine on the canvas and configuration options will appear with 8 different tabs: General, Build Information, Machine Resources, Storage, Network, Security, Properties, Profiles
  * General
    * Provide a name (ie F5_appliance1 or F5_appliance2)
    * Provide maximum instance, in our case the max instance was 1.
    * picGoesHere
  * Build Information
    * We used Server > Create > ImportOvfWorkflow to create our BIG-IPs, the OVA was modified to request Mgmt IP, Gateway, Root & Admin passwords.
      * [see F5 documentation for modifying OVA](https://clouddocs.f5.com/cloud/public/v1/vmware/vmware_setup.html#ova-properties-file-for-setting-management-ip-address-and-default-passwords)
    * We set up a file server(Nginx) in this environment to provide the URL for this step to host the OVA
    * picGoesHere
  * Machine Resources - set desired CPU, Memory, and Storage settings for your VEs
    * picGoesHere
  * Storage - we left default
  * Network - here is where you add NICs and match them to the vlan defined in vSphere
    * Add four network Nics, 0 through 3
    * Nic 0
      * Select 'Custom Properties' for nic 0 and select New
        * picGoesHere
      * Nic 0 = Management
      * In the Name field append 'Name' and in the value field enter the name of the vlan exactly as it's named in vSphere.  In our example this is: F5-MGMT
      * Click new again and enter a 'DNSSuffix' valid for your environment, this was only required for NIC0
    * Nic 1 thru 3
      * Select 'Custom Properties' for nic X and select New
      * In the Name field append 'Name' and in the value field enter the name of the vlan exactly as it's named in vSphere for each nic
      * picGoesHere
  * Security - empty in our use case
  * Properties 
    * here we selected the SovLabs modules/profiles that were created previously - IPAM profiles, Ansible Tower profiles, etc
      * pic here
    * Custom Properties Tab
      * This is where you'll set the custom OVA properties that were set, such as, mgmt IP info and root/admin passwords
        * pic here
      * If you see above there is also a 'Hostname' key, vRA provides some default key's that can but used.  In this case we are passing the Hostname to the blueprint, you could also use SovLabs plugin to dynamically create the name for you. 
  * Profiles - empty in our use case

# Finding the API endpoint to deploy blueprint:
* POST - ​Obtaining a token​
* GET - Obtaining the blueprint ID
* GET - Obtaining the blueprint declaration and required fields
* POST - Blueprint declaration to build virtual machines
