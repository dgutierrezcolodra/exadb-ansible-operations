# Lab 6 – One OCI CLI call

**Time:** 15 min · **Goal:** see how a playbook calls the OCI CLI, for the features that the collection doesn't have.

## Steps

1. List the Database Homes of your VM Cluster with the OCI CLI:

   ```bash
   ansible-playbook playbooks/listDbHomes.yml -i $CFG/dbhosts.oci.yml -e @$CFG/exadb-a.yml
   ```

2. Open `playbooks/listDbHomes.yml`. It has three parts:
   - `common/check_vars.yml`: the inputs;
   - `common/resolve.yml`: the OCIDs, found by name;
   - `common/oci_cli.yml`: the `oci` command with `argv` (no shell), and the JSON answer in `oci_out`.
3. Open `playbooks/common/oci_cli.yml`: the same task file runs every OCI CLI call of the repository.
4. Run the same command by hand. Take the OCIDs from the tasks *Show the result* of step 1:

   ```bash
   oci db db-home list --compartment-id <compartment OCID> --vm-cluster-id <VM Cluster OCID> --all
   ```

## Expected result

- Step 1: one line per Database Home, with its name, version and state: `lab-<xy>-v1` and `lab-<xy>-v2` are there. `changed=0`.
- Step 4: the same Database Homes, in JSON. The OCI CLI uses dashes in the keys (`display-name`, `db-version`).

## Check

The playbook has no `ansible.builtin.command` or `shell` task of its own: the CLI call is in the common task.
