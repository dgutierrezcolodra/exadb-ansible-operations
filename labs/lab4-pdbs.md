# Lab 4 – Two PDBs

1. Add a second PDB to your CDB (`cdb_name` in your configuration):

   ```bash
   ansible-playbook playbooks/createPDB.yml -i "$CFG/dbhosts.oci.yml" -e "@$CFG/exadb-a.yml" -e "new_pdb_name=LAB${LAB_ID:?Use the initials from Lab 3}P2"
   ```

2. Expect `changed=1`. Repeat the command with the same name and check that it reports `changed=0`.
3. Restart the second PDB. The `-e pdb_name=…` argument selects it for this run.

   ```bash
   ansible-playbook playbooks/restartPDB.yml -i "$CFG/dbhosts.oci.yml" -e "@$CFG/exadb-a.yml" -e "pdb_name=LAB${LAB_ID:?Use the initials from Lab 3}P2"
   ```

In OCI, open your CDB and confirm that both PDBs are open. Only the second was restarted.

[Next: Out-of-place patching](lab5-out-of-place.md)
