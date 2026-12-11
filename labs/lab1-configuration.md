# Lab 1 – Your configuration repository

**Time:** 20 min · **Goal:** your values live in your repository, not in the code.

## Steps

1. Create a private repository `nonprod-<project>` on your Git platform. For the lab, use `nonprod-<your-name>`.
2. Copy the content of `config-examples/nonprod-sales/` into it. Keep only the `dev/` folder, and rename `eu-frankfurt-1` to your paired OCI region.
3. Fill in `dev/<region>/exadb/exadb-a.yml` with **names, not OCIDs**. Use the names that you see in the OCI Console (**Manage in OCI**):
   - `compartment_name`: the number of your dev Google Cloud project (its compartment is under `MulticloudLink_ODBG_...`);
   - `exa_name`, `vm_cluster_name`;
   - `image_name`: the database software image for lab 3;
   - `vault_name` and the three `*_secret_name`: your OCI Vault and its secrets.

   Leave the other names for now: you add them in the next labs.
4. In `dev/<region>/exadb/dbhosts.oci.yml`, set the region and, in `groups`, the name of your dev VM Cluster.
5. Commit, open a merge request, and ask a colleague to review and merge it.
6. On the control node, point `CFG` to your dev folder and read the inventory:

   ```bash
   CFG=../nonprod-<your-name>/dev/<region>/exadb
   ansible-inventory -i $CFG/dbhosts.oci.yml --graph
   ```

## Expected result

The graph shows the group `exadb_dev` and the group `cluster_<VM Cluster name>` (dashes become `_`), with the private IPs of the VMs of your VM Cluster.

## Check

- In `exadb-ansible-operations`, `git status` shows no change: the code didn't change.
- Your configuration file has no password and no OCID.
