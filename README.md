# exadb-ansible-operations

Ansible playbooks for **Day 2 operations on ExaDB-D on Oracle AI Database@Google Cloud**.
Companion of the workshop *ExaDB-D Ansible Operations on Oracle AI Database@Google Cloud* (deck v2.4, December 2026).

## In one minute

- **Day 1** (Exadata Infrastructure, VM Cluster) happens in Google Cloud. **Day 2** (Database Homes, databases, patching, scaling) happens in OCI, with these playbooks.
- **This repository is code.** Your values (names, inventory) live in **your configuration repositories**, one folder per environment. See [`config-examples/`](config-examples/).
- **Names, not OCIDs.** In the configuration you write the names that you see in OCI. The playbooks look up the OCIDs when they run. If a name matches no resource, or more than one, the playbook stops before it changes anything.
- **Start with a read-only run.** From this repository, point `CFG` at your dev configuration and run the facts playbook.

```bash
CFG="../nonprod-sales/dev/eu-frankfurt-1/exadb"   # replace with your dev configuration folder
ansible-playbook playbooks/getFacts.yml -i "$CFG/dbhosts.oci.yml" -e "@$CFG/exadb-a.yml"
```

- **Read, then precheck, then change.** Every change is a merge request in the configuration repository, approved by another person.

## Set up (once)

1. **Control node** – a VM with Python 3.13 or later. For SSH tasks, use a VM in the VPC of the VM Cluster.

   ```bash
   pip install -r requirements.txt
   ansible-galaxy collection install -r requirements.yml
   oci setup config
   ```

2. **OCI access** – one OCI identity for non-production and another one for production, each in the matching OD@GCP group (for example `odbg-db-family-administrators`). To find resources by name, the identity must also list the compartments: `inspect compartments in tenancy`.
3. **Configuration** – create your repositories from [`config-examples/`](config-examples/) and fill in the names of your resources, as you see them in OCI (**Manage in OCI**). A value that still starts with `<` stops the playbook. The tenancy comes from the identity of the runner (`OCI_TENANCY`, or `tenancy` in its OCI config file).
4. **Passwords** – put the names of the vault and of the OCI Vault secrets in the configuration file, never passwords. See [docs/secrets.md](docs/secrets.md).
5. **Test** – both commands only read:

   ```bash
   ansible-inventory -i $CFG/dbhosts.oci.yml --graph
   ansible-playbook playbooks/getFacts.yml -i $CFG/dbhosts.oci.yml -e @$CFG/exadb-a.yml
   ```

## Operations

Add the inputs of the last column with `-e`. Everything else comes from the configuration file.
The header of each playbook lists all its inputs.

| Operation | Playbook | Add with `-e` |
|---|---|---|
| **Read only** | | |
| Read the VM Cluster and its VMs | `getFacts.yml` | – |
| List the guest OS updates / GI updates | `listVMCOSupdates.yml` / `listVMCGIupdates.yml` | – |
| List the Database Homes (OCI CLI example) | `listDbHomes.yml` | – |
| List the infrastructure maintenance runs | `manageInfraMaintenance.yml` | – |
| **Provisioning** | | |
| Create a database software image | `createDBSWImage.yml` | `image_display_name` `image_db_version` `image_patch_set` |
| Create a Database Home and a CDB | `createOHCDB.yml` | `db_home_display_name` `new_cdb_name` `new_pdb_name` |
| Create an empty Database Home | `createOH.yml` | `db_home_display_name` |
| Create a CDB in an existing home | `createCDB.yml` | `new_cdb_name` `new_pdb_name` |
| Create a PDB | `createPDB.yml` | `new_pdb_name` |
| Create a 19c non-CDB (SSH) | `createNonCDB.yml` | `new_db_name` `oracle_home` |
| Add a standby (Data Guard group) | `addStandby.yml` | – |
| Delete database resources | `deleteResources.yml` | `confirm_delete=true` and the `delete_*_name` to delete |
| **Change** | | |
| Scale the VM Cluster | `scaleVMC.yml` | `cpu_core_count` or `ocpu_count` (zero requires `confirm_shutdown=true`) |
| Restart a VM / force stop or reset it | `restartDBNode.yml` / `forceDBNode.yml` | – / `force_action=force-stop` or `force-reset` |
| Restart a CDB (SSH) / a PDB | `restartCDB.yml` / `restartPDB.yml` | – / – |
| Switchover, failover, reinstate | `dataGuardRoleChange.yml` | `dg_action` (`dg_site=primary` to switch back) |
| Open the standby for tests, and back | `snapshotStandby.yml` | `conversion=SNAPSHOT` or `PHYSICAL` |
| **Maintenance** | | |
| Precheck / apply a guest OS or GI update | `patchVMCOSGI-precheck.yml` / `patchVMCOSGI-apply.yml` | `update_version` `update_type=OS_UPDATE` or `GI_PATCH` |
| Online guest OS update (Exadata Live Update) | `liveUpdateOS.yml` | `update_version` (`apply=false`: precheck only) |
| Set the infrastructure maintenance preferences | `manageInfraMaintenance.yml` | `set_window=true` |
| Patch a Database Home in place | `patchInPlaceCDB-precheck.yml` / `patchInPlaceCDB-apply.yml` | – (`skip_datapatch=true` to run it later) |
| Move a database to a new home (out-of-place) | `patchOutOfPlaceCDB.yml` | – |
| Run datapatch on its own | `runDatapatch.yml` | – (`apply=false`: precheck only) |

**Older Release Update (N-1, N-2):** add `older_release=true` to `createDBSWImage`, `createOH`, `patchInPlaceCDB-*` or `liveUpdateOS`. Older than N-2: Service Request.

## Rules

- **Order:** read → precheck → change. VM Cluster (OS, GI) first, then Database Homes and databases.
- **Environments:** dev first, then test, then prod, with the same released tag of this repository.
- **Data Guard:** for Standby-First patches, patch the standby first.
- **Cross-region Data Guard** uses `MAXIMUM_PERFORMANCE` with `ASYNC` on Oracle AI Database@Google Cloud. See [Oracle's Data Guard setup guide](https://docs.oracle.com/en-us/iaas/Content/database-at-gcp/gcpbc-business-continuity-hadr-exadata-database.html).
- **Maintenance window:** from 24 hours before infrastructure maintenance, no guest VM image update and no GI upgrade.
- **After a change:** check the work request in the OCI Console, and run `terraform plan` on the Google Cloud stack: it must show no replacement ([one owner per field](docs/one-owner-per-field.md)).

## When it fails

| You see | Do this |
|---|---|
| `Set <name> in the configuration file ...` | The value is missing, or still `<...>`. Fix the configuration file, or pass `-e <name>=...`. |
| `<resource> '<name>': 0 found, 1 expected` | No resource has this name (terminated ones don't count). Check the name and the region in OCI. |
| `<resource> '<name>': 2 found, 1 expected` | Two resources have the same name. Rename one of them in OCI, or use a more precise name. |
| `Remove <key> ...: the configuration has names only` | An OCID in the configuration file or in `-e`. Remove it and set the name of the resource: the playbooks find the OCID. |
| `Set <name>_secret_name (OCI Vault) or <name> in an ansible-vault file` | The password is missing. See [docs/secrets.md](docs/secrets.md). |
| `Work request ...: FAILED` | Open the work request in the OCI Console and read its errors. |
| `OCI did not return a work request ID` | Check the operation in the OCI Console before retrying or continuing. The request may already be running. |
| `... state: FAILED` or `... failed. VM Cluster state: ...` | Read the lifecycle details in the OCI Console. Fix the cause, then run the precheck again. |
| `ansible-inventory --graph` shows no VMs | Check the region, the VM Cluster name in `groups`, and the OCI identity of that environment. |
| `0 VMs named ... in VM Cluster ...` | Check `db_node_name` (the host name of the VM) with `ansible-inventory --host <private IP>`. |
| Deprecation warnings (`ansible.module_utils._text`, `six`) | Expected with `oracle.oci` 5.5.0 on ansible-core 2.22. Keep ansible-core below 2.24. |

## More

- [labs/](labs/) – hands-on labs for your dev VM Cluster: install, configuration, facts, a Database Home with a CDB and two PDBs, out-of-place patching, and one OCI CLI call.
- [config-examples/](config-examples/) – how to build your configuration repositories.
- [docs/secrets.md](docs/secrets.md) – OCI Vault or ansible-vault.
- [docs/one-owner-per-field.md](docs/one-owner-per-field.md) – Terraform on Google Cloud and Ansible in OCI, without conflicts.
- [docs/developers.md](docs/developers.md) – for IaC developers: how the code works, and how to add an operation.
- [docs/pipeline.md](docs/pipeline.md) – run the playbooks from a pipeline: the rules of the reference implementation.
- The operating model: [Multi-Cloud Control Plane](https://github.com/oracle-devrel/technology-engineering/tree/main/oci-and-db/foundation/operations-advisory/multi-cloud-operating-models/multi-cloud-control-plane) and [Git Security](https://github.com/oracle-devrel/technology-engineering/tree/main/oci-and-db/foundation/operations-advisory/multi-cloud-operating-models/operational-security/git-security).

**Versions (December 1, 2026):** Python 3.13+, ansible-core `>=2.22,<2.24`, `oracle.oci` 5.5.0, OCI CLI 3.97.1, OCI Python SDK `>=2.152.1`. They are pinned in `requirements.txt`, `requirements.yml` and `execution-environment.yml`.

Sample code: test every playbook in a non-production VM Cluster first. License: MIT – see [LICENSE](LICENSE).
