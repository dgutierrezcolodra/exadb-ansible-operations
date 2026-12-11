# Passwords

No password goes in Git in clear text: not in this repository, not in the configuration repositories.

The playbooks need up to three passwords. For each one: if the variable is already set (ansible-vault), they use it; if not, they read the OCI Vault secret **by name**.

| Password | Option 1 – OCI Vault (recommended) | Option 2 – ansible-vault | Used by |
|---|---|---|---|
| `admin_password` | `admin_password_secret_name` | `admin_password` | createOHCDB, createCDB, createNonCDB, addStandby, dataGuardRoleChange, snapshotStandby |
| `tde_password` | `tde_password_secret_name` | `tde_password` | createOHCDB, createCDB, createNonCDB, createPDB |
| `pdb_admin_password` | `pdb_admin_password_secret_name` | `pdb_admin_password` | createPDB |

If none is set, the playbook stops and tells you which one is missing. Every task that handles a password runs with `no_log: true`.

## Option 1 – OCI Vault (recommended)

1. Create the secrets in OCI Vault, in the paired OCI region. Use separate secrets for each environment.
2. Give the OCI identity of each environment read access to the secrets of that environment only.
3. Put the name of the vault and the names of the secrets in the configuration file. No OCIDs:

```yaml
# nonprod-sales/dev/eu-frankfurt-1/exadb/exadb-a.yml
vault_name: vault-sales-dev
# vault_compartment_name: <compartment of the vault>   # only if it is not the compartment of the ExaDB-D
admin_password_secret_name: salesd-admin-password
tde_password_secret_name: salesd-tde-password
pdb_admin_password_secret_name: salesd-pdbadmin-password
```

The playbook finds the vault by name (`common/resolve.yml`), then reads the current version of each secret by its name in that vault (`common/get_secret.yml`: `oracle.oci.oci_secrets_secret_bundle_facts` with `secret_name` and `vault_id`).

## Option 2 – ansible-vault

An encrypted file next to the inventory of the environment, in the configuration repository. Ansible reads it for every host of the play, `localhost` included.

```bash
CFG=../nonprod-sales/dev/eu-frankfurt-1/exadb
mkdir -p $CFG/group_vars/all
cat > $CFG/group_vars/all/vault.yml <<'EOF'
admin_password: "<...>"
tde_password: "<...>"
pdb_admin_password: "<...>"
EOF
ansible-vault encrypt $CFG/group_vars/all/vault.yml

ansible-playbook playbooks/createPDB.yml -i $CFG/dbhosts.oci.yml -e @$CFG/exadb-a.yml \
  -e new_pdb_name=SALESPDB2 --vault-password-file <file>
```

Commit only the encrypted file. The vault password file stays in the runner of that environment, never in Git.

## The OCI CLI and passwords

The OCI CLI takes some passwords on the command line (`--database-admin-password`: Data Guard group, snapshot standby). Those tasks hide their output (`no_log`), but other users of the same machine can see the process list while the command runs. Use a dedicated runner.
