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

`  - name: Setup provider
    set_fact:
      provider:
        server: "{{VirtualMachine_Network0_Address}}"
        user: "{{bigip_username}}"
        password: "{{bigip_password}}"
        server_port: "{{bigip_port}}"
        validate_certs: "{{validate_certs}}"`


### build_provider (ipam/nios) [task] 

` 
 - name: Setup nios provider
    set_fact:
      nios_provider:
        host: "{{inventory_hostname}}"
        username: "{{ipam_username}}"
        password: "{{ipam_password}}" 
`


### Detailed explanation of playbooks/roles for each workflows


* Workflow1
* Workflow2
* Workflow3
* Workflow4