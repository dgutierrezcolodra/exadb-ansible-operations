# Lab 3 – A Database Home and a CDB

## Steps

1. Choose two uppercase initials. For example, `JD` uses homes `lab-JD-v1` and `lab-JD-v2`, CDB `LABJD` and PDBs `LABJDP1` and `LABJDP2`. Before your first run, check in the dev VM Cluster that these names are free. Keep the same initials through cleanup.

   ```bash
   read -rp "Your two uppercase initials: " LAB_ID
   ```

2. Create the home and its first CDB and PDB using the image named in your dev configuration.

   ```bash
   ansible-playbook playbooks/createOHCDB.yml -i "$CFG/dbhosts.oci.yml" -e "@$CFG/exadb-a.yml" \
     -e "db_home_display_name=lab-${LAB_ID:?Set your lab initials}-v1" -e "new_cdb_name=LAB${LAB_ID}" -e "new_pdb_name=LAB${LAB_ID}P1"
   ```

3. Save the actual names in your dev configuration. For initials `JD`, use the following values.

   ```yaml
   db_home_name: lab-JD-v1
   cdb_name: LABJD
   pdb_name: LABJDP1
   ```

4. Run step 2 again, with the same inputs.

## Expected result

- Step 2: `changed=1`, `failed=0`. The output shows the new Database Home and the CDB, with the state `AVAILABLE`. The passwords never appear (`no_log`).
- Step 4: no new resource. The module finds the Database Home that already exists, and changes nothing.

## Check

In **Manage in OCI**, open your new Database Home and check that it contains the CDB you named in step 2.

[Next: Two PDBs](lab4-pdbs.md)
