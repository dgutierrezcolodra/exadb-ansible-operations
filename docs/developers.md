# For IaC developers

How the code works, and how to change it. Operators only need the [README](../README.md).

## Structure

```
playbooks/
├── <operation>.yml        # MASTER playbook: one operation (createOHCDB, scaleVMC, ...)
└── common/<action>.yml    # COMMON task: one reusable action (oci_cli, create_db_home, wait_operation, ...)
```

- A **master playbook** checks the inputs, finds the OCIDs from the names (`common/resolve.yml`), then calls common tasks in order: `Step 1`, `Step 2`, ...
- A **common task** does one action, and many operations use it. Example: `common/create_db_home.yml` serves `createOH.yml` and `createOHCDB.yml`; `common/oci_cli.yml` serves every operation that needs the OCI CLI.
- **No values in the code.** Names, inventories and passwords come from the configuration repositories (`-i $CFG/dbhosts.oci.yml -e @$CFG/<exadb>.yml`). **No OCIDs in the configuration:** they are found at runtime.

## Conventions

| Topic | Rule |
|---|---|
| Inputs | Use `common/check_vars.yml` for required inputs and `assert` for operation-specific checks. |
| Names to OCIDs | Then call `common/resolve.yml` with what the master needs, for example `resolve: [cdb]`. It also finds what the CDB depends on (the compartment and the VM Cluster), and sets `cdb_ocid`, `vmc_ocid`, `compartment_ocid` for the common tasks. One match per name, or it stops. For SSH, resolve `db_node` and use `common/pick_vm.yml` to match its OCID to the inventory; for an update, `common/resolve_update.yml` (by version). |
| Passwords | Read them with `common/load_secrets.yml` (OCI Vault, or ansible-vault). Every task that handles one has `no_log: true`. |
| Outputs | Name new facts `created_*`: a `set_fact` never wins over a variable passed with `-e`. |
| Computed inputs | A master passes a value that it computed (for example `created_pdb_ocid`) with a name that isn't in the configuration file and isn't set by `common/resolve.yml`, like `target_pdb_ocid`: the configuration file always wins, and a fact wins over task vars. |
| Long operations | Modules use `wait_timeout`. CLI operations that include `common/wait_operation.yml` require a work request ID and continue only after it reports `SUCCEEDED`. |
| Errors | VM Cluster updates use `block` / `rescue` / `always` and show the update history on failure. |
| Safety | Deletion requires `confirm_delete=true`. Scaling to zero requires `confirm_shutdown=true`. |
| Names | Task names end with the Jinja value (`ansible-lint` rule `name[template]`). |

## oracle.oci module or OCI CLI?

**Module** (`oracle.oci` 5.5.0, May 2025): read the state (facts modules), create or delete with `state`, and the latest Release Update (N). Check the options with `ansible-doc oracle.oci.<module>`.

**OCI CLI**, always through `common/oci_cli.yml`: custom-image Database Home patches, features newer than May 2025 (Data Guard group, snapshot standby, force actions, Exadata Live Update, datapatch options), options that `ansible-doc` doesn't show, and older Release Updates (`--is-older-version-acknowledged true`). It runs with `argv` (no shell), parses the JSON answer into `oci_out` and keeps `oci_work_request`. Put sensitive options in the `oci_secret_input` mapping using OCI CLI JSON keys. The helper sends them on standard input and suppresses task output.

**dbaascli** over SSH, through `common/dbaascli.yml`: only what the OCI API can't do (start or stop a CDB, create a non-CDB).

## Add an operation

1. Write or reuse the common tasks. One action per file, inputs and outputs in the header.
2. Write the master playbook `playbooks/<operation>.yml`: header (what, tool, usage), `check_vars`, `resolve`, then the steps.
3. Add the new inputs to the files in `config-examples/`. A new kind of resource: add its lookup to `common/resolve.yml` (a facts module filtered by name, then `common/resolve_pick.yml`).
4. Add the playbook and its inputs to the [operation guide](operations.md).
5. Validate (below), then test it in a non-production VM Cluster.

## Validate before a release

Run these checks in the project virtual environment with the OCI collection and `ansible-lint` installed.

```bash
ANSIBLE_INVENTORY_ENABLED=host_list ansible-playbook --syntax-check -i localhost, playbooks/*.yml
ansible-lint --offline                       # production profile
```

`--syntax-check` doesn't open the common tasks (`include_tasks`): `ansible-lint` and `ansible-doc` cover them.

## Release

1. Update `CHANGELOG.md`.
2. Tag the release (`vX.Y.Z`) and create the GitHub release.
3. The configuration repositories pin the tag. Run it in non-production first, then in production.

## Not included on purpose

The out-of-place Grid Infrastructure update (August 2026): use the OCI Console or the OCI documentation for that flow.
