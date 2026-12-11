# Lab 3 – A Database Home and a CDB

**Time:** 30 min (most of it is waiting for OCI) · **Goal:** create database resources with a master playbook.

## Steps

1. Look at the master playbook: `playbooks/createOHCDB.yml`. It checks the inputs, finds the OCIDs by name, reads the passwords from OCI Vault, then creates the Database Home with the CDB.
2. Create the Database Home `lab-<xy>-v1` from the image `image_name` of your configuration, with the CDB `LAB<XY>` and its first PDB:

   ```bash
   ansible-playbook playbooks/createOHCDB.yml -i $CFG/dbhosts.oci.yml -e @$CFG/exadb-a.yml \
     -e db_home_display_name=lab-<xy>-v1 -e new_cdb_name=LAB<XY> -e new_pdb_name=LAB<XY>P1
   ```

3. Add the names to your configuration file, so the next labs can use them:

   ```yaml
   db_home_name: lab-<xy>-v1
   cdb_name: LAB<XY>
   pdb_name: LAB<XY>P1
   ```

4. Run step 2 again, with the same inputs.

## Expected result

- Step 2: `changed=1`, `failed=0`. The output shows the new Database Home and the CDB, with the state `AVAILABLE`. The passwords never appear (`no_log`).
- Step 4: no new resource. The module finds the Database Home that already exists, and changes nothing.

## Check

In the OCI Console (**Manage in OCI**), the VM Cluster has the Database Home `lab-<xy>-v1` with the CDB `LAB<XY>`.
