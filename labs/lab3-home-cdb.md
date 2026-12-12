# Lab 3 – A Database Home and a CDB

A Database Home contains the Oracle software. This lab creates a container database (CDB) in that home and its first pluggable database (PDB).

1. Choose two uppercase initials. For example, `JD` uses homes `lab-JD-v1` and `lab-JD-v2`, CDB `LABJD` and PDBs `LABJDP1` and `LABJDP2`. Before your first run, check in the dev VM Cluster that these names are free. Keep the same initials through cleanup.

   ```bash
   read -rp "Your two uppercase initials: " LAB_ID
   ```

2. Create the resources with the image you set in Lab 1.

   ```bash
   ansible-playbook playbooks/createOHCDB.yml -i "$CFG/dbhosts.oci.yml" -e "@$CFG/exadb-a.yml" \
     -e "db_home_display_name=lab-${LAB_ID:?Set your lab initials}-v1" -e "new_cdb_name=LAB${LAB_ID}" -e "new_pdb_name=LAB${LAB_ID}P1"
   ```

   Expect `changed=1` and `failed=0`. In **Manage in OCI**, open the new home and confirm that your CDB is `AVAILABLE`.

3. Update these existing fields in `$CFG/exadb-a.yml`. Replace `JD` with your initials.

   ```yaml
   db_home_name: lab-JD-v1
   cdb_name: LABJD
   pdb_name: LABJDP1
   ```

4. Repeat step 2. This time expect `changed=0`. The existing home and CDB are reused.

[Next: Two PDBs](lab4-pdbs.md)
