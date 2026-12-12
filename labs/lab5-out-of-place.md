# Lab 5 – Out-of-place patching


For out-of-place patching, create a Database Home at the target patch level and move the CDB to it. The move affects the selected CDB and leaves the original home in place. Check target home eligibility before moving a database in either direction. [Oracle Database Home move requirements](https://docs.oracle.com/en-us/iaas/exadatacloud/doc/manage-databases.html)

## Steps

1. In `$CFG/exadb-a.yml`, set `image_name` to the image with the additional one-off patch and `new_db_home_name` to your target home. Keep `db_home_name` pointing to the Lab 3 home until the move succeeds. For initials `JD`, the target could be:

   ```yaml
   image_name: img-sales-oneoff   # use your target image name
   new_db_home_name: lab-JD-v2
   ```

2. Create the new, empty Database Home from that image:

   ```bash
   ansible-playbook playbooks/createOH.yml -i "$CFG/dbhosts.oci.yml" -e "@$CFG/exadb-a.yml" -e "db_home_display_name=lab-${LAB_ID:?Use the initials from Lab 3}-v2"
   ```

3. Move your lab CDB to the target home.

   ```bash
   ansible-playbook playbooks/patchOutOfPlaceCDB.yml -i "$CFG/dbhosts.oci.yml" -e "@$CFG/exadb-a.yml"
   ```

4. After a successful move, set `db_home_name` to the target home in your configuration (for example, `lab-JD-v2`).

## Expected result

- Step 2: `changed=1`. The target home exists, empty, with the target image.
- Step 3: `changed=1`, `failed=0`. The database stops in the old home and restarts in the new home, with its two PDBs.

## Check

- In the OCI Console, check that your lab CDB is in the target home, the original lab home is empty, and the target software image lists the expected one-off patch. The two homes can show the same database version.
- The playbook used `cdb_name` to find the CDB inside the source home set in `db_home_name`.

[Next: List the Database Homes](lab6-oci-cli.md)
