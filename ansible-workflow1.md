Workflow 1 uses 4 playbooks 

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible-tower/ansible-tower-onboardingworkflow.png)


* **buildSOTF5Tenant.yaml**
* **pushSOTF5Tenant.yaml**
* **onboardHAPair.yaml**
* **buildInfra.yaml**



**buildSOTF5Tenant.yaml**

This role is responsible for the following

Get all the IPs necessary to build the 

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible/Workflow1/buildSOTF5Tenant/buildSOTF5Tenant.png)

**pushSOTF5Tenant.yaml**

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible/Workflow1/pushSOTF5Tenant/pushSOTF5Tenant.png)

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible/Workflow1/pushSOTF5Tenant/PustSOTF5Tenant-template.png)

**onboardHAPair.yaml**

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible/Workflow1/onboardHAPair/onboardHAPair.png)

**buildInfra.yaml**

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible/Workflow1/buildInfra/buildInfra.png)

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible/Workflow1/buildInfra/buildInfra-do.png)