# Lab 5 – Out-of-place patching

**Time:** 40 min (most of it is waiting for OCI) · **Goal:** patch a CDB by moving it to a new Database Home.

For out-of-place patching, create a Database Home at the target patch level and move the CDB to it. The move affects the selected CDB and leaves the original home in place. If you plan to move the CDB back, first confirm that the original home meets [Oracle's requirements for a target Database Home](https://docs.oracle.com/en-us/iaas/exadatacloud/doc/ecs-manage-dbhomes.html).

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
- The playbook used `cdb_name` to find the CDB inside the source home set in `db_home_name`.
