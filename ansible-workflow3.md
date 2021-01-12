Workflow 3 uses the following playbooks on top of workflow1 being reused

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible-tower/ansible-tower-upgrade-workflow.png)

* **prepUpgradeEnv.yaml**
*  **checkAS3URI.yaml**
*  **appBuilds.yaml**
*  **testAppsNew.yaml**
*  **testAppsCurrent.yaml**
*  **compareAppStatus.yaml**
*  **mapAppFQDNs.yaml**