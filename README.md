# ExaDB-D operations with Ansible

Use these playbooks to operate an Exadata VM Cluster on Oracle AI Database@Google Cloud. You can inspect the cluster, create databases, apply patches and manage Data Guard.

**Coming from the presentation?** Open the [hands-on labs](labs/README.md) and start with Lab 0 on your control node.

**You can run every playbook without entering resource OCIDs.** Use the resource names shown in OCI. For GI and guest OS patches, choose a version from the cluster’s update list. For a Database Home patch, choose the software image by name. Ansible looks up the IDs and stops if a lookup finds zero or multiple matches.

## First run in dev

1. Prepare a Linux control node with Python 3.13 or later and your dev OCI profile. Setting up a new API-key profile requires the user and tenancy OCIDs once. [Install and check access](labs/lab0-control-node.md)
2. Copy the dev configuration and enter your project number, OCI region and VM Cluster name. The setup instructions set `CFG` to your configuration folder. [Configure your environment](labs/lab1-configuration.md)
3. From the code repository, run the read-only cluster check.

```bash
ansible-playbook playbooks/getFacts.yml -i "$CFG/dbhosts.oci.yml" -e "@$CFG/exadb-a.yml"
```

Look for your cluster name, GI version and VM hostnames. Compare them with **Manage in OCI**. A successful read shows `changed=0` and `failed=0`. [Continue the workshop](labs/)

## Operations

Use the operation guide to find a playbook, its inputs and the checks to make before a change. Run each operation in dev before using the same release in production. [Operation guide](docs/operations.md) · [Troubleshooting](docs/operations.md#when-it-fails)

For provisioning or Data Guard, give the dev identity access to the required passwords. Operations that use SSH also need network access from the control node to the VM Cluster. [Configure passwords](docs/secrets.md)

## For platform teams

- [Configuration repository examples](config-examples/)
- [Run playbooks from a pipeline](docs/pipeline.md)
- [Manage shared fields with Terraform](docs/one-owner-per-field.md)
- [Develop and test a playbook](docs/developers.md)

[Release history](CHANGELOG.md) · [MIT license](LICENSE)
