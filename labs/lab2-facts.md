# Lab 2 – Facts by name, no OCIDs

**Time:** 15 min · **Goal:** read the state before any change, with names only.

## Steps

1. Read the VM Cluster and its VMs:

   ```bash
   ansible-playbook playbooks/getFacts.yml -i $CFG/dbhosts.oci.yml -e @$CFG/exadb-a.yml
   ```

   Look at the tasks *Show the result*: each one shows a name of your configuration and the OCID that the playbook found for it (`name -> OCID`).
2. Run it again with `-v`. In the result of the task *Get the VM Cluster*, find `system_version` (the Exadata image of the VMs) and `gi_version`.
3. Try a wrong name, to see what happens:

   ```bash
   ansible-playbook playbooks/getFacts.yml -i $CFG/dbhosts.oci.yml -e @$CFG/exadb-a.yml -e vm_cluster_name=does-not-exist
   ```

4. Open `playbooks/getFacts.yml` and `playbooks/common/resolve.yml`. Find the facts module that looks for the VM Cluster by its display name.

## Expected result

- Step 1: the name and the state of the VM Cluster, the CPU count, the GI version and the host names of the VMs. `changed=0`: these playbooks only read.
- Step 3: the run stops with `VM Cluster 'does-not-exist': 0 found, 1 expected.` Nothing changed.

## Check

- You never wrote an OCID.
- The GI version and the VMs are the same as in the OCI Console (**Manage in OCI**).
