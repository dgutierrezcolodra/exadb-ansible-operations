# Passwords

Store passwords in OCI Vault or in an encrypted Ansible Vault file. Configure only the passwords your operation needs. An encrypted variable takes precedence over a secret with the same purpose in OCI Vault.

| Password | Option 1 – OCI Vault (recommended) | Option 2 – ansible-vault | Used by |
|---|---|---|---|
| `admin_password` | `admin_password_secret_name` | `admin_password` | createOHCDB, createCDB, createNonCDB, addStandby, dataGuardRoleChange, snapshotStandby |
| `tde_password` | `tde_password_secret_name` | `tde_password` | createOHCDB, createCDB, createNonCDB, createPDB |
| `pdb_admin_password` | `pdb_admin_password_secret_name` | `pdb_admin_password` | createPDB |

If none is set, the playbook stops and tells you which one is missing. Every task that handles a password runs with `no_log: true`.

## Option 1 – OCI Vault (recommended)

1. Create the secrets in OCI Vault, in the paired OCI region. Use separate secrets for each environment.
2. Give the OCI identity of each environment read access to the secrets of that environment only.
3. Enter the vault and secret names in your environment file.

```yaml
# nonprod-sales/dev/eu-frankfurt-1/exadb/exadb-a.yml
vault_name: vault-sales-dev
# vault_compartment_name: <compartment of the vault>   # only if it is not the compartment of the ExaDB-D
admin_password_secret_name: salesd-admin-password
tde_password_secret_name: salesd-tde-password
pdb_admin_password_secret_name: salesd-pdbadmin-password
```

The playbook reads the current version of each named secret.

For a regional failover, keep a usable copy of the admin secret in the surviving region. The role-change playbook looks up the vault and reads its secret in the failover target region by default. Set `vault_region` to select another reachable region. Set `vault_name`, `vault_compartment_name` and `admin_password_secret_name` to the copy's values when they differ. An encrypted variables file on the surviving runner also works.

## Option 2 – ansible-vault

Create the encrypted file next to the dev inventory. From the code repository, use the same `CFG` as your playbooks. [Set the configuration path](../labs/README.md#where-to-run-the-commands)

```bash
mkdir -p "${CFG:?Set CFG to your dev configuration folder}/group_vars/all"
ansible-vault create "$CFG/group_vars/all/vault.yml"
```

In the editor, enter the password variables listed in the table above. Save the encrypted file and keep its unlock password outside Git. To use it, let Ansible prompt for the unlock password.

```bash
ansible-playbook playbooks/createPDB.yml -i "$CFG/dbhosts.oci.yml" -e "@$CFG/exadb-a.yml" \
  -e new_pdb_name=SALESPDB2 --ask-vault-pass
```

## The OCI CLI and passwords

Data Guard group operations and snapshot standby conversions send the admin password as JSON through standard input. The OCI CLI reads it with `--from-json file:///dev/stdin` on the Linux control node. The argument list contains the input path. Ansible suppresses the command and response logs for these calls.
