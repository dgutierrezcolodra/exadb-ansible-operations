# Hands-on labs

Start on the control node and work through the labs in order. Labs 0–2 check access and read the dev cluster. Labs 3–5 create two Database Homes, a CDB and two PDBs, then move the CDB. Lab 6 lists the homes before cleanup.

| Lab | Time | You do |
|---|---|---|
| [0 – Install the control node](lab0-control-node.md) | 15 min | Install Ansible, the collection and the OCI CLI. Test the access. |
| [1 – Your configuration repository](lab1-configuration.md) | 20 min | Create your configuration repository and fill in the names of your dev resources. |
| [2 – Facts by name, no OCIDs](lab2-facts.md) | 15 min | Read the VM Cluster and its VMs. See how the playbooks find the OCIDs from the names. |
| [3 – A Database Home and a CDB](lab3-home-cdb.md) | 30 min | Create a Database Home with a CDB and its first PDB. |
| [4 – Two PDBs](lab4-pdbs.md) | 15 min | Add a second PDB, run it again, restart it. |
| [5 – Out-of-place patching](lab5-out-of-place.md) | 40 min | Move the CDB to a home with the target patch. |
| [6 – One OCI CLI call](lab6-oci-cli.md) | 15 min | List the homes and check the result. |

## Before you start

- An ExaDB-D VM Cluster in your dev environment on Oracle AI Database@Google Cloud.
- A dev OCI identity that can list compartments, read the VM Cluster, DB nodes, VNICs and subnets, and manage the lab Database Homes and databases.
- An OCI Vault in dev with three secrets for SYS, the TDE wallet and the PDB administrator. The dev identity must be able to list the vault and read the current value of each secret.
- Two available database software images in the dev compartment. For Lab 3, use the current Release Update. For Lab 5, use a second image at that Release Update with an additional approved one-off patch. Get both image names and the patch number from your DBA team. [Oracle database software images](https://docs.oracle.com/en-us/iaas/exadatacloud/doc/ecc-manage-images.html)
- A Git platform (for example GitHub) for your configuration repository.

## Where to run the commands

Lab 0 puts the playbooks in `~/exadb-workshop/exadb-ansible-operations/`. Run the workshop commands from that folder. The `labs/` directory holds the instructions.

Lab 1 puts your private configuration beside the playbooks in `~/exadb-workshop/nonprod-workshop/`. In Bash, `$CFG` points to its `dev/<region>/exadb/` folder. Edit `$CFG/exadb-a.yml` for resource names and `$CFG/dbhosts.oci.yml` for inventory.

Keep the same Bash session through cleanup. If you open a new terminal after Lab 1, restore your settings before continuing.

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

## Clean up (after lab 6)

Check the CDB and both home names in the dev console before running these commands. They delete the lab CDB without a final backup, then remove its homes.

```bash
ansible-playbook playbooks/deleteResources.yml -i "${CFG:?Set CFG as in lab 1}/dbhosts.oci.yml" -e "@$CFG/exadb-a.yml" -e confirm_delete=true \
  -e "delete_cdb_name=LAB${LAB_ID:?Use the initials from lab 3}" -e "delete_db_home_name=lab-${LAB_ID}-v2" -e perform_final_backup=false
ansible-playbook playbooks/deleteResources.yml -i "${CFG:?Set CFG as in lab 1}/dbhosts.oci.yml" -e "@$CFG/exadb-a.yml" -e confirm_delete=true \
  -e "delete_db_home_name=lab-${LAB_ID:?Use the initials from lab 3}-v1"
```

[Find another operation](../docs/operations.md)
