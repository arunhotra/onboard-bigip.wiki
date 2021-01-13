Workflow 3 uses the following playbooks on top of workflow1 being reused

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible-tower/ansible-tower-upgrade-workflow.png)

* **onboarding workflow [(workflow 1 reused)](https://github.com/arunhotra/onboard-bigip/wiki/ansible-workflow1)**
* **prepUpgradeEnv.yaml**
*  **checkAS3URI.yaml**
*  **appBuilds.yaml [(workflow 2 reused)](https://github.com/arunhotra/onboard-bigip/wiki/ansible-workflow2) **
*  **testAppsNew.yaml**
*  **testAppsCurrent.yaml**
*  **compareAppStatus.yaml**
*  **mapAppFQDNs.yaml**