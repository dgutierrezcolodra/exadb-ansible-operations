# Lab 0 – Install the control node

1. Open Bash on your Linux control node. Check that `python3 --version` reports 3.13 or later and that `git --version` works.
2. Get the workshop playbooks.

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

4. If the `DEFAULT` profile in `~/.oci/config` already uses your dev identity and region, go to step 5. Otherwise, get your user OCID, tenancy OCID and dev OCI region from your administrator and configure an API key.

   ```bash
   oci setup config
   ```

   If you generated a key pair, open your OCI user profile, go to **API keys** and upload the public key (`oci_api_key_public.pem` by default). Keep the private key on the control node. [OCI CLI setup](https://docs.oracle.com/en-us/iaas/Content/API/SDKDocs/cliinstall.htm)

5. Test the access, once with the OCI CLI and once with the collection:

   ```bash
   oci os ns get
   ansible localhost -m oracle.oci.oci_object_storage_namespace_facts
   ```

Both commands should return the same Object Storage namespace. If they differ or either fails, check the profile and API key before continuing. Check the installed versions with `ansible --version` (core 2.22 or 2.23) and `oci --version` (3.97.1). [Troubleshooting](../docs/operations.md#when-it-fails)

[Next: Your configuration repository](lab1-configuration.md)
