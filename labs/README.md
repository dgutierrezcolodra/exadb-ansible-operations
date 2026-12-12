# Hands-on labs

Work through Labs 0–6 in order, then clean up. Labs 0–2 are read-only in OCI. Lab 3 is the first to create resources.

| Stage | Labs, in order | Time |
|---|---|---|
| Get ready | [0. Check tools and OCI access](lab0-control-node.md) · [1. Set up your configuration](lab1-configuration.md) · [2. Read the cluster by name](lab2-facts.md) | 50 min |
| Create | [3. Create a Database Home and CDB](lab3-home-cdb.md) · [4. Work with two PDBs](lab4-pdbs.md) | 45 min |
| Patch and verify | [5. Move the CDB and check its new home](lab5-out-of-place.md) · [6. List both homes with the OCI CLI](lab6-oci-cli.md) | 55 min |

For Lab 0, use a Linux machine with Bash, Git, Python 3.13 or later and a dev OCI identity. This machine is your **control node**. You can check access before the VM Cluster is ready.

## What you need for Labs 1–6

- An ExaDB-D VM Cluster in your dev environment on Oracle AI Database@Google Cloud.
- A dev OCI identity that can list compartments, read the VM Cluster, DB nodes, VNICs and subnets, and manage the lab Database Homes and databases.
- An OCI Vault in dev with three secrets for SYS, the TDE wallet and the PDB administrator. The dev identity must be able to list the vault and read the current value of each secret.
- Two available database software images in the dev compartment. For Lab 3, use the current Release Update. For Lab 5, use a second image at that Release Update with an additional approved one-off patch. Get both image names and the patch number from your DBA team. [Oracle database software images](https://docs.oracle.com/en-us/iaas/exadatacloud/doc/ecc-manage-images.html)
- Access to a Git platform where you can create a private repository and push changes.

## Where to run the commands

Run playbooks from `~/exadb-workshop/exadb-ansible-operations/`. Lab 1 sets `$CFG` to your private configuration folder in the neighbouring `nonprod-workshop` repository. Edit `$CFG/exadb-a.yml` for resource names and `$CFG/dbhosts.oci.yml` for the inventory (the list of VMs Ansible discovers).

Keep the same Bash session through cleanup.

<details>
<summary>Returning in a new terminal after Lab 1?</summary>


```bash
cd ~/exadb-workshop/exadb-ansible-operations
source .venv/bin/activate
read -rp "OCI region used in Lab 1: " REGION
CFG="../nonprod-workshop/dev/${REGION:?}/exadb"
ls "$CFG/exadb-a.yml" "$CFG/dbhosts.oci.yml"
```

If you already started Lab 3, set `LAB_ID` to the same two uppercase initials you used to create the resources.

```bash
read -rp "Initials used in Lab 3: " LAB_ID
```

</details>

## Clean up (after lab 6)

**This deletes the lab CDB and its PDBs without a final backup.** In the dev console, confirm the CDB is in your `-v2` home and the `-v1` home is empty. Check both names against your Lab 3 initials.

```bash
ansible-playbook playbooks/deleteResources.yml -i "${CFG:?Set CFG as in lab 1}/dbhosts.oci.yml" -e "@$CFG/exadb-a.yml" -e confirm_delete=true \
  -e "delete_cdb_name=LAB${LAB_ID:?Use the initials from lab 3}" -e "delete_db_home_name=lab-${LAB_ID}-v2" -e perform_final_backup=false
```

Once that succeeds, remove the empty source home.

```bash
ansible-playbook playbooks/deleteResources.yml -i "${CFG:?Set CFG as in lab 1}/dbhosts.oci.yml" -e "@$CFG/exadb-a.yml" -e confirm_delete=true \
  -e "delete_db_home_name=lab-${LAB_ID:?Use the initials from lab 3}-v1"
```

After both commands succeed, confirm in OCI that the lab CDB and both lab homes have been removed.

[Find another operation](../docs/operations.md)
