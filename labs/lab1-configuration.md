# Lab 1 – Your configuration repository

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

3. From your VM Cluster in Google Cloud, select **Manage in OCI**. Open `$CFG/exadb-a.yml` in a text editor and enter your dev values.

   | Field | What to enter |
   |---|---|
   | `compartment_name` | Your Google Cloud project number, in quotes. |
   | `exa_name`, `vm_cluster_name` | The Exadata infrastructure and dev VM Cluster names. |
   | `image_name` | The source database software image for Lab 3. |
   | `vault_name`, `*_secret_name` | The vault name and the three secret names. |

   You’ll fill in the database names in Lab 3.
4. In `$CFG/dbhosts.oci.yml`, set the region and, in `groups`, the name of your dev VM Cluster.
5. From the playbook repository, check which VMs Ansible can see.

   ```bash
   ansible-inventory -i "$CFG/dbhosts.oci.yml" --graph
   ```

   Check that `exadb_dev` and `cluster_<your_cluster_name>` contain the expected private IPs. Dashes in the cluster name become underscores. If VMs are missing, check the region, cluster name and OCI permissions.

6. Check that password fields refer to secret names. Commit the configuration and push your branch to the private repository.

   ```bash
   git -C ../nonprod-workshop add "dev/$REGION/exadb"
   git -C ../nonprod-workshop commit -m "Configure the dev ExaDB workshop"
   git -C ../nonprod-workshop push -u origin workshop-dev
   ```

   On your Git platform, open a pull or merge request from `workshop-dev` to the default branch. Ask a colleague to review and merge it.

[Next: Check the dev cluster](lab2-facts.md)
