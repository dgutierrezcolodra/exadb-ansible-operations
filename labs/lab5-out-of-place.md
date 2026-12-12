# Lab 5 – Out-of-place patching

You’ll move your CDB to a second Database Home with the target patch. The database restarts during the move. Check that the target home is eligible before moving in either direction. [Oracle move requirements](https://docs.oracle.com/en-us/iaas/exadatacloud/doc/manage-databases.html)

1. In `$CFG/exadb-a.yml`, set the target image and home. Keep `db_home_name` pointing to the Lab 3 home. For initials `JD`, the target settings would look like this.

   ```yaml
   image_name: img-sales-oneoff   # use your target image name
   new_db_home_name: lab-JD-v2
   ```

2. Create the new, empty Database Home from that image:

   ```bash
   ansible-playbook playbooks/createOH.yml -i "$CFG/dbhosts.oci.yml" -e "@$CFG/exadb-a.yml" -e "db_home_display_name=lab-${LAB_ID:?Use the initials from Lab 3}-v2"
   ```

3. When the target home is available and empty, move your CDB.

   ```bash
   ansible-playbook playbooks/patchOutOfPlaceCDB.yml -i "$CFG/dbhosts.oci.yml" -e "@$CFG/exadb-a.yml"
   ```

4. Expect `changed=1` and `failed=0` for the move. In OCI, check that the target home contains your CDB, the source home is empty and the target image lists the expected one-off patch. Both homes can show the same database version.
5. After verifying the move, update `db_home_name` in `$CFG/exadb-a.yml` to the target home (for example, `lab-JD-v2`).

[Next: List the Database Homes](lab6-oci-cli.md)
