> > > The following diagram illustrates a sample lab architecture required for the solution.

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/architechture/lab_diagram.png)


## Prerequisites for this solution

* Ansible tower (3.7 and above)
* BIG-IP ova image (custom can be used to avoid default passwords)
* BIG-IQ (7.1) - for licensing**
* vRA (integrated with vSphere and fully functioning)
* IPAM (infoblox DDI)
* github account
* postman (optional)

Structure of the [infrastructure repository](https://github.com/arunhotra/infra-repo)

 Datacenter (top-level),
 big-ip-hostname .json (inside each datacenter),
 envDefaultBuildvalues.json (inside each datacenter)