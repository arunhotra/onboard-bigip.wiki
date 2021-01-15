***
> * vRealize Automation version ​​7.6.0.850
> * The following assumes you have a working vRA environment, appropriate credentials/permissions, and necessary prerequisites.
***


### vRA Blueprints
##### In our case this is serves as the template to build two BIG-IP virtual machines which will be used to create an HA BIG-IP pair

* In vRA navigate to Design > Blueprints > New
* Select 'Machine Types' in the left hand column and then drag and drop vSphere Machine to the canvas
  * pic here
* Select the vSphere machine on the canvas and configuration options will appear with 8 different tabs: General, Build Information, Machine 
  * Resources, Storage, Network, Security, Properties, Profiles
  * General - self explanatory
  * Build Information
    * We used Server > Create > ImportOvfWorkflow to create our BIG-IPs, the OVA was modified to request Mgmt IP, gateway, root & admin passwords. 
    * We set up a file server(Nginx) in this environment to provide the URL for this step to host the OVA
  * Machine Resources - CPU & Memory settings
  * Storage - self explanatory
  * Network - empty if using the SovLabs plugin
  * Security - empty in our use case
  * Properties 
    * here we selected the SovLabs modules/profiles that were created previously - IPAM profiles, Ansible Tower profiles, etc
      * pic here
    * Custom Properties Tab
      * This is where you'll set the custom OVA properties that were set, such as, mgmt IP info and root/admin passwords
        * pic here
      * If you see above there is also a 'Hostname' key, vRA provides some default key's that can but used.  In this case we are passing the Hostname to the blueprint, you could also use SovLabs plugin to dynamically create the name for you. 
  * Profiles - empty in our use case

### Finding the API endpoint to deploy blueprint:
* POST - ​Obtaining a token​
* GET - Obtaining the blueprint ID
* GET - Obtaining the blueprint declaration and required fields
* POST - Blueprint declaration to build virtual machines
