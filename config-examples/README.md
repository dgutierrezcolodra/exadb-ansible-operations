# Configuration examples

Copy these examples into your configuration repositories and set the resource names for each environment.

```
nonprod-sales/                     # nonprod-<project>: one repository for dev, test (and uat)
├── .github/CODEOWNERS.example     # Cloud Operations owns .github/; reviewers per environment
├── dev/eu-frankfurt-1/            # <environment>/<OCI region>/
│   └── exadb/                     # one folder per component
│       ├── dbhosts.oci.yml        # inventory of the VMs of this environment
│       └── exadb-a.yml            # one file per ExaDB-D: names (no OCIDs), secret names, inputs
└── test/eu-frankfurt-1/
    └── exadb/
prod-sales/                        # prod-<project>: production, its own repository
├── .github/CODEOWNERS.example
└── prod/eu-frankfurt-1/
    └── exadb/
```

The layout follows the project repositories of the [Multi-Cloud Control Plane](https://github.com/oracle-devrel/technology-engineering/tree/main/oci-and-db/foundation/operations-advisory/multi-cloud-operating-models/multi-cloud-control-plane): `nonprod-<project>` and `prod-<project>`, one folder per environment and region, one folder per component. `sales` is an example project name.

`eu-frankfurt-1` is an example: it is the OCI region paired with Google Cloud `europe-west3` (Frankfurt). Use the paired OCI region of your Google Cloud region.

## Create your repositories

1. Copy `nonprod-sales/` and `prod-sales/` into two new private repositories, `nonprod-<project>` and `prod-<project>`.
2. Fill in the names of your resources, as you see them in OCI. No OCIDs: the playbooks find them at runtime, and a name must match exactly one resource. A value that still starts with `<` stops the playbook.
3. Rename `.github/CODEOWNERS.example` to `.github/CODEOWNERS` and set your GitHub teams.
4. Protect `main`: pull request, at least one approval, no direct push.

## Run an operation

Your pipeline checks out a released tag of `exadb-ansible-operations` and the configuration repository, then runs:

```bash
CFG="../nonprod-sales/dev/eu-frankfurt-1/exadb"
ansible-playbook playbooks/getFacts.yml -i "$CFG/dbhosts.oci.yml" -e "@$CFG/exadb-a.yml"
```

| When | What runs | Runner |
|---|---|---|
| Merge request opened | Ansible `--check` or a read-only operation | the runner of that environment |
| After the merge, approved by another person | the approved operation (OCI precheck or change), with the same files | the runner of that environment |

Production has its own repository, reviewers, runner and OCI identity. The [Multi-Cloud Control Plane](https://github.com/oracle-devrel/technology-engineering/tree/main/oci-and-db/foundation/operations-advisory/multi-cloud-operating-models/multi-cloud-control-plane) is a full reference implementation of this flow.
