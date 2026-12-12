# Lab 0 – Install the control node

## Steps

1. Use a Linux VM with Python 3.13 or later, for example a Compute Engine VM in the VPC of your VM Cluster.
2. Open Bash on the control node. The workshop uses two folders under `~/exadb-workshop`. Start by getting the playbooks.

   ```bash
   mkdir -p ~/exadb-workshop
   cd ~/exadb-workshop
   git clone --branch v1.0.1 --single-branch https://github.com/dgutierrezcolodra/exadb-ansible-operations.git
   cd exadb-ansible-operations
   ```

   If you received a source archive, extract it under `~/exadb-workshop`, name the extracted folder `exadb-ansible-operations` and open Bash in that folder.

3. From the folder containing `ansible.cfg`, install Ansible, the OCI collection and the OCI CLI.

   ```bash
   python3 -m venv .venv && source .venv/bin/activate
   python -m pip install -r requirements.txt
   ansible-galaxy collection install -r requirements.yml
   ```

4. The workshop uses the `DEFAULT` profile in `~/.oci/config`. If it already points to your dev identity and cluster region, go to step 5. For a new API key, have your OCI user OCID, tenancy OCID and the OCI region of your dev VM Cluster ready. Run the setup command and follow its prompts.

   ```bash
   oci setup config
   ```

   If you generated a key pair, open your OCI user profile, go to **API keys** and upload the public key (`oci_api_key_public.pem` by default). Keep the private key on the control node. [OCI CLI setup](https://docs.oracle.com/en-us/iaas/Content/API/SDKDocs/cliinstall.htm)

5. Test the access, once with the OCI CLI and once with the collection:

   ```bash
   oci os ns get
   ansible localhost -m oracle.oci.oci_object_storage_namespace_facts
   ```

## Expected result

- Both commands return the Object Storage namespace of your tenancy.
- Deprecation warnings about `ansible.module_utils._text` or `six` are expected with `oracle.oci` 5.5.0 on ansible-core 2.22.

## Check

```bash
ansible --version          # ansible-core 2.22 or 2.23
oci --version              # 3.97.1
```

[Next: Your configuration repository](lab1-configuration.md)
