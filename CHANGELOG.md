# Changelog

## 1.0.1 – 2026-12-12

- Send Data Guard CLI passwords through standard input.
- Match SSH targets by DB node OCID within the selected compartment and cluster.
- Create cross-region standbys in the destination region. Resolve failovers from the surviving site and verify association roles after changes.
- Use identical image and datapatch options for in-place precheck and apply. Preserve literal CLI arguments.
- Verify that the requested CDB is available in the returned Database Home.
- Read the current secret version when resolving OCI Vault secrets by name.
- Stop when an explicitly supplied inventory cannot be parsed.
- Guide DBAs from a new control node to their first read-only check. Document patch selection by version or image name.

## 1.0.0 – December 2026

First release, companion of the workshop *ExaDB-D Ansible Operations on Oracle AI Database@Google Cloud*.

- One master playbook per operation. A master playbook checks the inputs, finds the OCIDs and calls common tasks. The common tasks do the work.
- Names, not OCIDs: the configuration file has the names that you see in OCI. The playbooks find the OCIDs when they run (`common/resolve.yml`). Each name must match one resource only, or the playbook stops before any change. The lookups only read, also with `--check`.
- Passwords from OCI Vault, by the name of the vault and of the secret, or from an ansible-vault file. `no_log` on every task that handles a password.
- The `oracle.oci` modules first, the OCI CLI for the features the collection doesn't have, and SSH (`dbaascli`, `srvctl`) only for tasks inside the VMs.
- Dynamic inventory: the VMs are found by the name of their VM Cluster and their host name. No IP addresses.
- Create is idempotent: the module finds what already exists. The OCI CLI and `dbaascli` calls have no such check: run them once.
- Configuration repositories as in the project repositories of the Multi-Cloud Control Plane: see `config-examples/`.
- Labs: install, configuration, facts by name, a Database Home and a CDB, two PDBs, out-of-place patching, and one OCI CLI call.
