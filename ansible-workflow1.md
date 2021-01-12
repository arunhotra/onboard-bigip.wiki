Workflow 1 uses 4 playbooks 

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible-tower/ansible-tower-onboardingworkflow.png)


* **buildSOTF5Tenant.yaml**
* **pushSOTF5Tenant.yaml**
* **onboardHAPair.yaml**
* **buildInfra.yaml**



**buildSOTF5Tenant.yaml**

This role is responsible for the following

* _Get all the IPs necessary to build the HA pair, i.e. mgmt IPs, self IPs, float IP. For this , it talks to the IPAM and gets the next available IP._

* _Talk to the tower API and create a group called `{{bigip1_hostname}}_{{bigip2_hostname}}_{{ version }}`. Then talk to the tower API again and add the BIG-IP1 and BIG-IP2 host in that group._

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible/Workflow1/buildSOTF5Tenant/buildSOTF5Tenant.png)

**pushSOTF5Tenant.yaml**

This role is responsible for the following

* _Gather the different IPs shared by the previous playbook. Populate a template using these values. _

* _Push this populated template to the infra-repo for future use_

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible/Workflow1/pushSOTF5Tenant/pushSOTF5Tenant.png)

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible/Workflow1/pushSOTF5Tenant/PustSOTF5Tenant-template.png)

**onboardHAPair.yaml**

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible/Workflow1/onboardHAPair/onboardHAPair.png)

**buildInfra.yaml**

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible/Workflow1/buildInfra/buildInfra.png)

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible/Workflow1/buildInfra/buildInfra-do.png)