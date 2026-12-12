# Lab 1 – Your configuration repository

## Steps

1. On your Git platform, create a private repository named `nonprod-<your-name>`, initialize it with a README and copy its clone URL.
2. From the root of `exadb-ansible-operations`, clone your configuration repository into the local folder `../nonprod-workshop`. Use the same OCI region as in Lab 0.

   ```bash
   read -rp "Configuration repository clone URL: " CONFIG_URL
   git clone "${CONFIG_URL:?}" ../nonprod-workshop
   git -C ../nonprod-workshop switch -c workshop-dev
   read -rp "Dev OCI region (e.g. eu-frankfurt-1): " REGION
   CFG="../nonprod-workshop/dev/${REGION:?}/exadb"
   mkdir -p "$CFG"
   cp -i config-examples/nonprod-sales/dev/eu-frankfurt-1/exadb/*.yml "$CFG/"
   ```

3. Open `$CFG/exadb-a.yml` and enter the names shown in **Manage in OCI**.

   | Field | What to enter |
   |---|---|
   | `compartment_name` | Your numeric Google Cloud project number, in quotes. |
   | `exa_name`, `vm_cluster_name` | The Exadata infrastructure and dev VM Cluster names. |
   | `image_name` | The source database software image for Lab 3. |
   | `vault_name`, `*_secret_name` | The vault name and the three secret names. |

   You’ll fill in the database names in Lab 3.
4. In `$CFG/dbhosts.oci.yml`, set the region and, in `groups`, the name of your dev VM Cluster.
5. Commit your dev configuration and push the branch to your private repository. Open a pull or merge request for `workshop-dev` and ask a colleague to review and merge it.

   ```bash
   git -C ../nonprod-workshop add "dev/$REGION/exadb"
   git -C ../nonprod-workshop commit -m "Configure the dev ExaDB workshop"
   git -C ../nonprod-workshop push -u origin workshop-dev
   ```
6. From the code repository root, read the inventory.

   ```bash
   ansible-inventory -i "$CFG/dbhosts.oci.yml" --graph
   ```

## Expected result

The graph shows the group `exadb_dev` and the group `cluster_<VM Cluster name>` (dashes become `_`), with the private IPs of the VMs of your VM Cluster. If either group or any expected VM is missing, check the region, cluster name and inventory permissions before continuing.

## Check

- If you used Git, `git status` in the code repository shows no changes.
- Your configuration file has no password and no OCID.

[Next: Check the dev cluster](lab2-facts.md)
