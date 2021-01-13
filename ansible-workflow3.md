Workflow 3 uses the following playbooks on top of workflow1 being reused

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible-tower/ansible-tower-upgrade-workflow.png)

* **onboarding workflow [(workflow 1 reused)](https://github.com/arunhotra/onboard-bigip/wiki/ansible-workflow1)**
* **prepUpgradeEnv.yaml**
*  **checkAS3URI.yaml**
*  **appBuilds.yaml [(workflow 2 reused)](https://github.com/arunhotra/onboard-bigip/wiki/ansible-workflow2)**
*  **testAppsNew.yaml**
*  **testAppsCurrent.yaml**
*  **compareAppStatus.yaml**
*  **mapAppFQDNs.yaml**



***

* **prepUpgradeEnv.yaml**

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible/Workflow3/upg-workflow-prep-env.png)

*  **checkAS3URI.yaml**

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible/Workflow3/upg-workflow-checkAS3URI.png)

*  **testAppsNew.yaml** and *  **testAppsCurrent.yaml**

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible/Workflow3/upg-workflow-testApps.png)

*  **compareAppStatus.yaml**

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible/Workflow3/upg-workflow-compare-status.png)

*  **mapAppFQDNs.yaml**

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible/Workflow3/upg-workflow-map-fqdns.png)

