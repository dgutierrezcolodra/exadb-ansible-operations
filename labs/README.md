# Hands-on labs

Labs for the workshop *ExaDB-D Ansible Operations on Oracle AI Database@Google Cloud*. Start with Lab 0 to check your OCI access. Labs 1 and 2 use your **dev VM Cluster** to check the inventory and read its state. Labs 3 to 5 make changes in dev, and Lab 6 reads back the result. Follow the labs in order.

| Lab | Time | You do |
|---|---|---|
| [0 – Install the control node](lab0-control-node.md) | 15 min | Install Ansible, the collection and the OCI CLI. Test the access. |
| [1 – Your configuration repository](lab1-configuration.md) | 20 min | Create your configuration repository and fill in the names of your dev resources. |
| [2 – Facts by name, no OCIDs](lab2-facts.md) | 15 min | Read the VM Cluster and its VMs. See how the playbooks find the OCIDs from the names. |
| [3 – A Database Home and a CDB](lab3-home-cdb.md) | 30 min | Create a Database Home with a CDB and its first PDB. |
| [4 – Two PDBs](lab4-pdbs.md) | 15 min | Add a second PDB, run it again, restart it. |
| [5 – Out-of-place patching](lab5-out-of-place.md) | 40 min | Create a new Database Home with a newer image and move the CDB to it. |
| [6 – One OCI CLI call](lab6-oci-cli.md) | 15 min | Run a playbook that calls the OCI CLI, read it, and run the same command by hand. |

## Before you start

- A dev VM Cluster on Oracle AI Database@Google Cloud for Labs 1 to 6. You can run Lab 0 with an OCI identity before the cluster is ready.
- An OCI identity for dev, in an OD@GCP group (for example `odbg-db-family-administrators`), that can also list the compartments (`inspect compartments in tenancy`).
- An OCI Vault in dev with three secrets: the admin (SYS) password, the TDE wallet password and the PDB admin password.
- For lab 5: a database software image with a newer Release Update than the image of lab 3. Your instructor gives you its name, or you create it with `createDBSWImage.yml` (start it during lab 3: it takes time).
- A Git platform (for example GitHub) for your configuration repository.

## Rules

- **Dev only.** Every command uses the files of your dev folder (`$CFG`).
- **Your own names.** In these labs, `<xy>` means your initials, in lowercase or uppercase as shown, so that your resources don't collide with the resources of other people.
- **Names, not OCIDs.** Your configuration has names. The playbooks find the OCIDs at runtime, and a name must match exactly one resource.
- **Code and configuration apart.** You change only your configuration repository, never the code.

Each lab has the same parts: goal, steps, expected result, and check.

## Clean up (after lab 6)

Delete what you created, in this order. The CDB is a lab database: no final backup.

```bash
ansible-playbook playbooks/deleteResources.yml -i $CFG/dbhosts.oci.yml -e @$CFG/exadb-a.yml -e confirm_delete=true \
  -e delete_cdb_name=LAB<XY> -e delete_db_home_name=lab-<xy>-v2 -e perform_final_backup=false
ansible-playbook playbooks/deleteResources.yml -i $CFG/dbhosts.oci.yml -e @$CFG/exadb-a.yml -e confirm_delete=true \
  -e delete_db_home_name=lab-<xy>-v1
```

## More examples

The labs use a few playbooks. The repository has more operations, all with the same pattern: Data Guard (add a standby, switchover, snapshot standby), VM Cluster updates (guest OS, GI, Exadata Live Update), in-place patching, scaling, infrastructure maintenance, and dbaascli over SSH. See the list in the [main README](../README.md#operations), and run them in dev first.
