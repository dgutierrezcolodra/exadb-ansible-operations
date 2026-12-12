# Lab 4 – Two PDBs

## Steps

1. Add a second PDB to your CDB (`cdb_name` in your configuration):

   ```bash
   ansible-playbook playbooks/createPDB.yml -i "$CFG/dbhosts.oci.yml" -e "@$CFG/exadb-a.yml" -e "new_pdb_name=LAB${LAB_ID:?Use the initials from Lab 3}P2"
   ```

2. Run step 1 again, with the same name.
3. Restart the new PDB. With `-e`, you choose another PDB than the one of your configuration:

   ```bash
   ansible-playbook playbooks/restartPDB.yml -i "$CFG/dbhosts.oci.yml" -e "@$CFG/exadb-a.yml" -e "pdb_name=LAB${LAB_ID:?Use the initials from Lab 3}P2"
   ```

## Expected result

- Step 1: `changed=1`. The CDB contains the first PDB from Lab 3 and the PDB you just added.
- Step 2: no new PDB. The module finds the PDB that already exists.
- Step 3: only the second PDB stops and starts (`LABAMP2` if your initials are `AM`).

## Check

In the OCI Console, the CDB shows both PDBs, open.

[Next: Out-of-place patching](lab5-out-of-place.md)
