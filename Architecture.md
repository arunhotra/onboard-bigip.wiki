The following diagram illustrates a sample lab architecture required for the solution.

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/architechture/lab_diagram.png)


## Prerequisites for this solution

* Ansible tower (3.7 and above)
* BIG-IP ova image (custom can be used to avoid default passwords)
* BIG-IQ (7.1) - for licensing**
* vRA (integrated with vSphere and fully functioning)
* IPAM (infoblox DDI)
* github account
* postman (optional)

### Structure of the [infrastructure repository](https://github.com/arunhotra/infra-repo)

These are the two types of files under each datacenter

*  [big-ip-hostname](https://raw.githubusercontent.com/arunhotra/infra-repo/master/virtualDataCenter/bigip-example.json) - Contains the IP information like management IPs and Self IPs.


*  [envDefaultBuildvalues](https://raw.githubusercontent.com/arunhotra/infra-repo/master/virtualDataCenter/envDefaultBuildvalues.json) - Contains the default information for that particular datacenter, e.g. DNS,NTP, AS3 and DO RPM values, SNMP etc.

### Structure of the [app repository](https://github.com/arunhotra/app-repo)

App repository consists of yaml files for each application. Inside, it contains app related truths like app_name, IPs, template to use for that app etc. [Here](https://raw.githubusercontent.com/arunhotra/app-repo/master/app1.yaml) is a sample app.

