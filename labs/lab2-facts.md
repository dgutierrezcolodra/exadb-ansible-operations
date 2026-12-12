# Lab 2 – Check the dev cluster

Run your first playbook from the code repository. `-i` selects your inventory and `-e "@$CFG/exadb-a.yml"` loads your dev resource names.

```bash
ansible-playbook playbooks/getFacts.yml -i "$CFG/dbhosts.oci.yml" -e "@$CFG/exadb-a.yml"
```

Check the cluster name, GI version and VM hostnames against **Manage in OCI**. The recap should show `changed=0` and `failed=0`. Add `-v` if you also want the guest VM image version (`system_version`).

**Optional.** Try a cluster name that does not exist.

```bash
ansible-playbook playbooks/getFacts.yml -i "$CFG/dbhosts.oci.yml" -e "@$CFG/exadb-a.yml" -e vm_cluster_name=does-not-exist
```

The expected result is `VM Cluster 'does-not-exist': 0 found, 1 expected.` The override applies only to this command.

[Next: A Database Home and a CDB](lab3-home-cdb.md)
