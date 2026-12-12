# ExaDB-D operations with Ansible: hands-on labs and examples

Learn to use Ansible on Exadata Database Service on Dedicated Infrastructure (ExaDB-D) on Oracle AI Database@Google Cloud. In a dev VM Cluster, you’ll create a database, move it to a patched Database Home and verify the result.

**[Start the hands-on labs](labs/README.md)** · About 2½ hours. Lab 0 covers installation and OCI access. A playbook is a file of tasks that Ansible runs in order.

The playbooks are training examples. Before using one in production, adapt it to your environment, test it in non-production and follow your team’s change process.

**Select resources by name.** Enter the resource names shown in Oracle Cloud Infrastructure (OCI). Ansible resolves their identifiers (OCIDs) and stops if a lookup finds zero or multiple matches. For Grid Infrastructure and guest OS patches, choose the listed version. For a Database Home patch, choose the image name. A new API-key profile requires the user and tenancy OCIDs once during setup.

## Reference

- [Find a playbook and its inputs](docs/operations.md)
- [Interpret an error message](docs/operations.md#when-it-fails)
- [Configure passwords for provisioning or Data Guard](docs/secrets.md)

## For platform teams

- [Configuration repository examples](config-examples/)
- [Run playbooks from a pipeline](docs/pipeline.md)
- [Manage shared fields with Terraform](docs/one-owner-per-field.md)
- [Develop and test a playbook](docs/developers.md)

[Release history](CHANGELOG.md) · [MIT license](LICENSE)
