# Lab 6 – List the Database Homes

From the code repository, run the read-only playbook.

```bash
ansible-playbook playbooks/listDbHomes.yml -i "$CFG/dbhosts.oci.yml" -e "@$CFG/exadb-a.yml"
```

Look for both homes you created. Each line shows the name, version and state. The recap should show `changed=0`.

## Optional CLI comparison

To see the underlying OCI response, copy the compartment and VM Cluster OCIDs from the playbook’s *Show the result* tasks and run the command below. The playbook itself finds both IDs by name.

```bash
read -rp "Compartment OCID: " COMPARTMENT_ID
read -rp "VM Cluster OCID: " CLUSTER_ID
oci db db-home list --compartment-id "$COMPARTMENT_ID" --vm-cluster-id "$CLUSTER_ID" --all
```

The JSON output should list the same homes.

[Finish the workshop and clean up](README.md#clean-up-after-lab-6)
