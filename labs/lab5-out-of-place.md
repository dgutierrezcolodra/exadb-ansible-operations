# Lab 5 – Out-of-place patching

**Time:** 40 min (most of it is waiting for OCI) · **Goal:** patch a CDB by moving it to a new Database Home.

Out-of-place patching is the method that Oracle recommends: you create a new Database Home with the target version, then you move the database to it. Only the database that you move is affected, and the old home stays: to go back, you move the database back.

## Steps

1. In your configuration file, set the newer image and the name of the new home:

   ```yaml
   image_name: <the image with the newer Release Update>
   new_db_home_name: lab-<xy>-v2
   ```

2. Create the new, empty Database Home from that image:

   ```bash
   ansible-playbook playbooks/createOH.yml -i $CFG/dbhosts.oci.yml -e @$CFG/exadb-a.yml -e db_home_display_name=lab-<xy>-v2
   ```

3. Move the CDB `LAB<XY>` to the new home:

   ```bash
   ansible-playbook playbooks/patchOutOfPlaceCDB.yml -i $CFG/dbhosts.oci.yml -e @$CFG/exadb-a.yml
   ```

4. In your configuration file, set `db_home_name: lab-<xy>-v2`: the CDB is now there.

## Expected result

- Step 2: `changed=1`. The new home `lab-<xy>-v2` exists, empty, with the newer version.
- Step 3: `changed=1`, `failed=0`. The database stops in the old home and restarts in the new home, with its two PDBs.

## Check

- In the OCI Console, the CDB `LAB<XY>` is in `lab-<xy>-v2`, with the new version. The home `lab-<xy>-v1` is still there, empty.
- The playbook found the CDB by its name, in every home of the VM Cluster: you didn't write any OCID.
