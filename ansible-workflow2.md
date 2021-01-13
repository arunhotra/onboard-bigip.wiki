Workflow 2 uses 2 playbooks

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible-tower/ansible-tower-app_workflow.png)


* **appBuilds.yaml**
* **mapAppFQDNs.yaml**




***



* **appBuilds.yaml**

This play is responsible for the following

_* Determine the active host_
_* From the app-repo, obtain the truths about an application and use it to build an as3 declaration._
_* To achieve this, it builds the app components for each app first. Then it loops each app inside of the template to create the AS3 declaration for that tenant. Then AS3 API is invoked with the body consisting of a declaration for the tenant.  This same process is repeated for all tenants_

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible/Workflow2/appbuilds.png)

* **mapAppFQDNs.yaml**

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible/Workflow2/app-workflow-map-fqdns.png)