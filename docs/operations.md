# Operations

Run commands from the code repository using the dev configuration folder (`CFG`) from [Lab 1](../labs/lab1-configuration.md). Operations that run over SSH also need network access from the control node to the VM Cluster. To list available Grid Infrastructure (GI) patches, run the following command.

```bash
ansible-playbook playbooks/listVMCGIupdates.yml -i "$CFG/dbhosts.oci.yml" -e "@$CFG/exadb-a.yml"
```

Choose a playbook below. The last column lists inputs you can pass with `-e`.

## Read cluster state

| Operation | Playbook | Add with `-e` |
|---|---|---|
| Read the VM Cluster and its VMs | [getFacts.yml](../playbooks/getFacts.yml) | – |
| List the guest OS updates / GI updates | [listVMCOSupdates.yml](../playbooks/listVMCOSupdates.yml) / [listVMCGIupdates.yml](../playbooks/listVMCGIupdates.yml) | – |
| List the Database Homes (OCI CLI example) | [listDbHomes.yml](../playbooks/listDbHomes.yml) | – |
| List the infrastructure maintenance runs | [manageInfraMaintenance.yml](../playbooks/manageInfraMaintenance.yml) | – |

## Create and delete resources

| Operation | Playbook | Add with `-e` |
|---|---|---|
| Create a database software image | [createDBSWImage.yml](../playbooks/createDBSWImage.yml) | `image_display_name` `image_db_version` `image_patch_set` |
| Create a Database Home and a CDB | [createOHCDB.yml](../playbooks/createOHCDB.yml) | `db_home_display_name` `new_cdb_name` `new_pdb_name` |
| Create an empty Database Home | [createOH.yml](../playbooks/createOH.yml) | `db_home_display_name` |
| Create a CDB in an existing home | [createCDB.yml](../playbooks/createCDB.yml) | `new_cdb_name` `new_pdb_name` |
| Create a PDB | [createPDB.yml](../playbooks/createPDB.yml) | `new_pdb_name` |
| Create a 19c non-CDB (SSH) | [createNonCDB.yml](../playbooks/createNonCDB.yml) | `new_db_name` `oracle_home` |
| Add a standby (Data Guard group) | [addStandby.yml](../playbooks/addStandby.yml) | – |
| Delete database resources | [deleteResources.yml](../playbooks/deleteResources.yml) | `confirm_delete=true` and the `delete_*_name` to delete |

## Operate the cluster and databases

| Operation | Playbook | Add with `-e` |
|---|---|---|
| Scale the VM Cluster | [scaleVMC.yml](../playbooks/scaleVMC.yml) | `cpu_core_count` or `ocpu_count` (zero requires `confirm_shutdown=true`) |
| Restart a VM / force stop or reset it | [restartDBNode.yml](../playbooks/restartDBNode.yml) / [forceDBNode.yml](../playbooks/forceDBNode.yml) | – / `force_action=force-stop` or `force-reset` |
| Restart a CDB (SSH) / a PDB | [restartCDB.yml](../playbooks/restartCDB.yml) / [restartPDB.yml](../playbooks/restartPDB.yml) | – / – |
| Switchover, failover, reinstate | [dataGuardRoleChange.yml](../playbooks/dataGuardRoleChange.yml) | `dg_action` (`dg_site=primary` to switch back) |
| Open the standby for tests, and back | [snapshotStandby.yml](../playbooks/snapshotStandby.yml) | `conversion=SNAPSHOT` or `PHYSICAL` |

## Maintain and patch

| Operation | Playbook | Add with `-e` |
|---|---|---|
| Precheck / apply a guest OS or GI update | [patchVMCOSGI-precheck.yml](../playbooks/patchVMCOSGI-precheck.yml) / [patchVMCOSGI-apply.yml](../playbooks/patchVMCOSGI-apply.yml) | `update_version` `update_type=OS_UPDATE` or `GI_PATCH` |
| Online guest OS update (Exadata Live Update) | [liveUpdateOS.yml](../playbooks/liveUpdateOS.yml) | `update_version` (`apply=false`: precheck only) |
| Set the infrastructure maintenance preferences | [manageInfraMaintenance.yml](../playbooks/manageInfraMaintenance.yml) | `set_window=true` |
| Patch a Database Home in place | [patchInPlaceCDB-precheck.yml](../playbooks/patchInPlaceCDB-precheck.yml) / [patchInPlaceCDB-apply.yml](../playbooks/patchInPlaceCDB-apply.yml) | – (`skip_datapatch=true` to run it later) |
| Move a database to a new home (out-of-place) | [patchOutOfPlaceCDB.yml](../playbooks/patchOutOfPlaceCDB.yml) | – |
| Run datapatch on its own | [runDatapatch.yml](../playbooks/runDatapatch.yml) | – (`apply=false`: precheck only) |

## Data Guard

For cross-region failover, run `dataGuardRoleChange.yml` from a surviving runner. This play uses only localhost, so omit the dynamic DB-host inventory during an outage. With an encrypted variables file, pass it explicitly using `-e @"$CFG/group_vars/all/vault.yml"` and your vault password option. With OCI Vault, make the admin secret available at the failover site. [Secret configuration](secrets.md)

## Choose a patch

For a GI patch or guest OS update, list the versions available for your cluster. Pass the same `update_type` and `update_version` to precheck and apply. For a GI upgrade, list with `-e gi_update_type=GI_UPGRADE` and use `update_type=GI_UPGRADE`.

Exadata Live Update applies eligible guest OS fixes while the VMs stay online. The default mode (`ONLINE_HIGHCVSS`) applies high-severity and critical security fixes. Schedule any pending changes that need a rolling reboot in a maintenance window.

For in-place Database Home patches, pass the same `skip_datapatch`, `skip_closed_pdbs` and `older_release` values to precheck and apply. Set `db_home_name` and `image_name` in your configuration. Apply skips a home that already reports that image.

If your release needs older-version acknowledgement, the standard GI and guest OS patch playbooks do not pass it. Use the OCI CLI for that case, or `liveUpdateOS.yml` for a supported guest OS update.

For an older Release Update (N-1 or N-2), add `older_release=true` to `createDBSWImage`, `createOH`, `patchInPlaceCDB-*` or `liveUpdateOS`. For an earlier release, open a Service Request.

## Before making changes

- **Order:** read → precheck → change. VM Cluster (OS, GI) first, then Database Homes and databases.
- Use a reviewed change in the configuration repository. Run the same release in dev, test and then production, with the identity for each environment.
- **Data Guard:** for Standby-First patches, patch the standby first.
- **Cross-region Data Guard** uses `MAXIMUM_PERFORMANCE` with `ASYNC` on Oracle AI Database@Google Cloud. See [Oracle's Data Guard setup guide](https://docs.oracle.com/en-us/iaas/Content/database-at-gcp/gcpbc-business-continuity-hadr-exadata-database.html).
- **Maintenance window:** from 24 hours before infrastructure maintenance, no guest VM image update and no GI upgrade.
- **After a change:** check the work request in the OCI Console, and run `terraform plan` on the Google Cloud stack: it must show no replacement ([one owner per field](one-owner-per-field.md)).

## When it fails

| You see | Do this |
|---|---|
| `Set <name> in the configuration file ...` | The value is missing, or still `<...>`. Fix the configuration file, or pass `-e <name>=...`. |
| `<resource> '<name>': 0 found, 1 expected` | No resource has this name (terminated ones don't count). Check the name and the region in OCI. |
| `<resource> '<name>': 2 found, 1 expected` | Two resources have the same name. Rename one of them in OCI, or use a more precise name. |
| `Remove <key> ...: the configuration has names only` | Remove the OCID from your inputs and set the resource name. |
| `Set <name>_secret_name (OCI Vault) or <name> in an ansible-vault file` | The password is missing. See [secrets.md](secrets.md). |
| `Work request ...: FAILED` | Open the work request in the OCI Console and read its errors. |
| `OCI did not return a work request ID` | Check the operation in the OCI Console before retrying or continuing. The request may already be running. |
| `... state: FAILED` or `... failed. VM Cluster state: ...` | Read the lifecycle details in the OCI Console. Fix the cause, then run the precheck again. |
| `ansible-inventory --graph` shows no VMs | Check the inventory region and the runner’s OCI access. If only the environment group is empty, check its VM Cluster name in `groups`. |
| `0 VMs named ... in VM Cluster ...` | Get the VM hostnames from `getFacts.yml`. Check that the selected node appears in the dynamic inventory. |
| Deprecation warnings (`ansible.module_utils._text`, `six`) | Expected with `oracle.oci` 5.5.0 on ansible-core 2.22. Keep ansible-core below 2.24. |
