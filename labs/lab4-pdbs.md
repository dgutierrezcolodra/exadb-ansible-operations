# Lab 4 – Two PDBs

**Time:** 15 min · **Goal:** the same operation, run with other inputs.

## Steps

1. Add a second PDB to your CDB (`cdb_name` in your configuration):

   ```bash
   ansible-playbook playbooks/createPDB.yml -i $CFG/dbhosts.oci.yml -e @$CFG/exadb-a.yml -e new_pdb_name=LAB<XY>P2
   ```

2. Run step 1 again, with the same name.
3. Restart the new PDB. With `-e`, you choose another PDB than the one of your configuration:

   ```bash
   ansible-playbook playbooks/restartPDB.yml -i $CFG/dbhosts.oci.yml -e @$CFG/exadb-a.yml -e pdb_name=LAB<XY>P2
   ```

## Expected result

- Step 1: `changed=1`. The CDB `LAB<XY>` has two PDBs: `LAB<XY>P1` and `LAB<XY>P2`.
- Step 2: no new PDB. The module finds the PDB that already exists.
- Step 3: the PDB stops, then starts. Only `LAB<XY>P2` restarts.

## Check

In the OCI Console, the CDB shows both PDBs, open.
