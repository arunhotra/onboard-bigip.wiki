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

**Variables used in the manage-secret role**

* bigip_username: admin
* bigiq_pass: "{{ vault_bigiq_password }}"
* bigip_port: 443
* validate_certs: no

* ipam_hostname: ipam.example1.com
* ipam_username: admin
* ipam_password: "{{ vault_ipam_password }}"

* bigiq: 10.254.29.123
* bigiq_user: admin
* bigip_password: "{{ vault_bigip_password }}"
* lic_pool: F5-BIG-VE-BT-1G-V16-LIC

* tower_username: admin
* tower_password: "{{vault_tower_password }}"


* VRA_username: lsimon
* VRA_tenant: f5
* VRA_password: "{{ vault_VRA_password }}"

* catalog_map:
*   v15: "a41ac7f6-20be-47a7-ba9f-0591d78dc8e9"
*   v16: "46bf0a77-faa9-4465-bb56-c91937db3198"

* type_filter_map:
*   v15: "BIGIPHAPair"
*   v16: "BIGIPHAPair_v16"

* business_group_id: 7641c8bd-32d1-4e57-acd2-61a21ea759fa
* requestedFor: lsimon@vsphere.local
### build_provider (ipam/nios) [task] 

Commonly used throughout to build the provider variable from secrets. This fact "{{nios_provider}}" is used to authenticate to the IPAM across several tasks.


![](https://github.com/arunhotra/onboard-bigip/blob/master/images/ansible/common/nios-provider.png)


### Detailed explanation of playbooks/roles for each workflows


* [Workflow1](https://github.com/arunhotra/onboard-bigip/wiki/ansible-workflow1)
* [Workflow2](https://github.com/arunhotra/onboard-bigip/wiki/ansible-workflow2)
* [Workflow3](https://github.com/arunhotra/onboard-bigip/wiki/ansible-workflow3)
* [Workflow4](https://github.com/arunhotra/onboard-bigip/wiki/ansible-workflow4)