### Explanation of playbooks/roles common to workflows

### manage-secret [role]

We use a role called **manage-secret** to manage all the secrets. The key-values pairs are defined in main.yaml and the values for the sensitive data are defined in secrets.yaml, which is explicitly imported.

**`NOTE: The manage-secret is the first role every playbook calls so that it can consume all the secrets to use in tasks`**

To change the vault password 

`ansible-vault rekey roles/manage-secret/secrets.yaml`

To decrypt 

`ansible-vault decrypt roles/manage-secret/secrets.yaml`

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible/common/manage-secret.png)

### build_provider (BIG-IP) [task] 

Commonly used throughout to build the provider variable from secrets. This fact "{{provider}}" is used to authenticate to the BIGIP across several tasks.

![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible/common/bigip-provider.png)


### build_provider (ipam/nios) [task] 

Commonly used throughout to build the provider variable from secrets. This fact "{{nios_provider}}" is used to authenticate to the IPAM across several tasks.


![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible/common/nios-provider.png)


### Detailed explanation of playbooks/roles for each workflows


* [Workflow1](https://github.com/arunhotra/onboard-bigip/wiki/ansible-workflow1)
* [Workflow2](https://github.com/arunhotra/onboard-bigip/wiki/ansible-workflow2)
* [Workflow3](https://github.com/arunhotra/onboard-bigip/wiki/ansible-workflow3)
* [Workflow4](https://github.com/arunhotra/onboard-bigip/wiki/ansible-workflow4)