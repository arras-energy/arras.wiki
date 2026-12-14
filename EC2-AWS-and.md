<html><head></head><body><h1>Arras Energy EC2 image: AWS and GitHub setup</h1>
<p>For <a href="https://github.com/arras-energy/arras/pull/151">arras-energy/arras PR #151</a> (issue <a href="https://github.com/arras-energy/arras/issues/150">#150</a>), workflow <strong>EC2 image</strong>. 2026-12-14.</p>
<h2>What this setup does</h2>
<p>The workflow <code>.github/workflows/ec2.yaml</code> builds an Amazon Machine Image (AMI) in your AWS account. To do that, GitHub Actions needs permission to start a temporary EC2 instance, turn it into an AMI, and clean up afterwards.</p>
<p>The setup below gives it that permission without storing any AWS password or access key in GitHub. It uses <strong>OIDC</strong>: AWS is told to trust short-lived identity tokens that GitHub issues to workflow runs of <code>arras-energy/arras</code> on the <code>main</code> branch, and only those runs may use one IAM role with limited EC2 permissions.</p>

Part | Task | Where | Time
-- | -- | -- | --
1 | Pick a region and check it has a default VPC | AWS | 5 min
2 | Add GitHub as an identity provider in IAM | AWS | 5 min
3 | Create the permissions policy | AWS | 10 min
4 | Create the IAM role that GitHub uses | AWS | 10 min
5 | Make the Docker image package public | GitHub | 5 min
6 | Set the repository variables | GitHub | 5 min
7 | Merge PR #151 and run the first build | GitHub | ~20 min
8 | Launch a test instance and open the page | AWS | 15 min
9 | Costs, cleanup, and troubleshooting | — | —


</li>
<li>
<p>When done testing: EC2 → <strong>Instances</strong> → select <code>arras-test</code> → <strong>Instance state</strong> → <strong>Terminate (delete) instance</strong>. Projects on the instance are deleted with it.</p>
</li>
</ol>
<p>If your IP address changes (for example on another network), edit the security group's inbound rules and choose <strong>My IP</strong> again.</p>
<hr>
<h2>Part 9. Costs, cleanup, and troubleshooting</h2>
<h3>Costs</h3>
<p>Check current AWS prices for your region.</p>
<ul>
<li>Each build runs a <code>t3.small</code> instance for about 10 to 15 minutes: a few cents.</li>
<li>Each kept AMI stores an EBS snapshot of the used part of its 16 GiB disk; with <code>EC2_KEEP_AMIS=3</code> this is usually under a few dollars a month.</li>
<li>Test instances cost money while running, and their disks while they exist. Terminate them when done.</li>
<li>Optional: set a budget alert in <strong>Billing and Cost Management</strong> → <strong>Budgets</strong> → <strong>Create budget</strong> → <strong>Monthly cost budget</strong>.</li>
</ul>
<h3>Turning builds off and removing everything</h3>
<ul>
<li><strong>To turn the automatic builds off:</strong> delete the <code>AWS_ROLE_ARN</code> variable (Part 6). The build job is then skipped; nothing fails.</li>
<li><strong>To remove everything:</strong> delete the AMIs (EC2 → <strong>AMIs</strong> → <strong>Actions</strong> → <strong>Deregister AMI</strong>) and their snapshots (EC2 → <strong>Snapshots</strong>, tag <code>Application</code> = <code>arras</code>), the role and policy <code>arras-ec2-image-builder</code> (IAM), and, if nothing else uses it, the identity provider <code>token.actions.githubusercontent.com</code>.</li>
</ul>
<h3>Troubleshooting</h3>
<p>Look at the failed step of the <strong>build</strong> job.</p>
<p><strong><code>Not authorized to perform sts:AssumeRoleWithWebIdentity</code></strong></p>
<ul>
<li>The trust policy (Part 4 step 13) has a wrong Account ID, its <code>sub</code> line does not match what GitHub sends (see <em>About the <code>sub</code> line</em> in Part 4; this repository needs <code>repo:arras-energy@118282969/arras@1330987296:ref:refs/heads/main</code>), or the run was started from a branch other than <code>main</code>.</li>
<li>The identity provider (Part 2) is missing, or its audience is not <code>sts.amazonaws.com</code>.</li>
<li><code>AWS_ROLE_ARN</code> has a typo or extra spaces.</li>
</ul>
<p><strong><code>Could not load credentials</code>, or the build job shows as skipped</strong></p>
<ul>
<li><code>AWS_ROLE_ARN</code> is not set, or is set as a secret instead of a variable (it must be on the <strong>Variables</strong> tab).</li>
</ul>
<p><strong><code>UnauthorizedOperation</code> or <code>You are not authorized to perform this operation</code> during <em>Build the AMI</em></strong></p>
<ul>
<li>The policy (Part 3) is not attached to the role, or the JSON was changed. The message names the missing action; add it to the policy. An organization-wide rule (Service Control Policy) can also block it; ask your AWS organization administrator.</li>
</ul>
<p><strong><code>No default VPC for this user</code> or <code>VPCIdNotSpecified</code></strong></p>
<ul>
<li>The region has no default VPC; see Part 1.</li>
</ul>
<p><strong><code>VcpuLimitExceeded</code> or <code>InstanceLimitExceeded</code></strong></p>
<ul>
<li>The account's EC2 limits are too low (common in new accounts). Open <strong>Service Quotas</strong> → <strong>Amazon EC2</strong> → <strong>Running On-Demand Standard (A, C, D, H, I, M, R, T, Z) instances</strong> and request an increase to at least 4 vCPUs.</li>
</ul>
<p><strong><code>Error response from daemon: ... unauthorized</code> or <code>denied</code> in the Packer output, when pulling <code>ghcr.io/arras-energy/arras</code></strong></p>
<ul>
<li>The package is not public; see Part 5.</li>
</ul>
<p><strong><code>manifest unknown</code> or <code>not found</code> for <code>ghcr.io/arras-energy/arras:sha-...</code></strong></p>
<ul>
<li>The Docker workflow did not push that tag. Run the <strong>EC2 image</strong> workflow by hand with the tag <code>latest</code>.</li>
</ul>
<p><strong>Timeout waiting for SSH</strong></p>
<ul>
<li>A security rule in your account blocks inbound SSH to the temporary <code>packer_...</code> security group, or the default VPC's subnets do not assign public IP addresses. Check <strong>VPC</strong> → <strong>Subnets</strong>: the default subnets should have <strong>Auto-assign public IPv4 address</strong> = Yes.</li>
</ul>
<p><strong>The page does not open in the browser (Part 8)</strong></p>
<ul>
<li>The security group does not allow ports 8070–8090 from your current IP address, or <code>sudo systemctl status arras</code> shows the service is not running; <code>journalctl -u arras</code> shows why.</li>
</ul></body></html># Arras Energy EC2 image: AWS and GitHub setup

For [[arras-energy/arras PR #151](https://github.com/arras-energy/arras/pull/151)](https://github.com/arras-energy/arras/pull/151) (issue [[#150](https://github.com/arras-energy/arras/issues/150)](https://github.com/arras-energy/arras/issues/150)), workflow **EC2 image**. 2026-12-14.

## What this setup does

The workflow `.github/workflows/ec2.yaml` builds an Amazon Machine Image (AMI) in your AWS account. To do that, GitHub Actions needs permission to start a temporary EC2 instance, turn it into an AMI, and clean up afterwards.

The setup below gives it that permission without storing any AWS password or access key in GitHub. It uses **OIDC**: AWS is told to trust short-lived identity tokens that GitHub issues to workflow runs of `arras-energy/arras` on the `main` branch, and only those runs may use one IAM role with limited EC2 permissions.

| Part | Task | Where | Time |
|---|---|---|---|
| 1 | Pick a region and check it has a default VPC | AWS | 5 min |
| 2 | Add GitHub as an identity provider in IAM | AWS | 5 min |
| 3 | Create the permissions policy | AWS | 10 min |
| 4 | Create the IAM role that GitHub uses | AWS | 10 min |
| 5 | Make the Docker image package public | GitHub | 5 min |
| 6 | Set the repository variables | GitHub | 5 min |
| 7 | Merge PR #151 and run the first build | GitHub | ~20 min |
| 8 | Launch a test instance and open the page | AWS | 15 min |
| 9 | Costs, cleanup, and troubleshooting | — | — |

**You need:**

- Administrator access to the AWS console.
- Admin access to the `arras-energy/arras` repository, and owner access to the `arras-energy` GitHub organization (for Part 5).

**Terms used below:**

- **Region**: the AWS data center location, such as `us-west-2` (Oregon). The region menu is at the top right of the AWS console, next to your account name. AMIs exist in one region only.
- **IAM**: Identity and Access Management, the AWS service for users, roles, and permissions. IAM is global (no region).
- **Role**: a set of permissions that someone or something can temporarily take on. Here, GitHub Actions takes on the role during a build.
- **ARN**: Amazon Resource Name, the full ID of an AWS item, for example `arn:aws:iam::123456789012:role/arras-ec2-image-builder`.
- **Account ID**: your 12-digit AWS account number. Click your account name at the top right of the console; the Account ID is shown in the menu.

> Write your Account ID here: `____________________`

---

## Part 1. Pick a region and check it has a default VPC

The workflow builds in `us-west-2` (Oregon) unless you set `AWS_REGION` in Part 6. Use the region closest to the people who will use the page.

Packer starts the temporary build instance in the region's **default VPC** (the network AWS creates in every region for new accounts). Check that it exists:

1. Sign in to the AWS console: <https://console.aws.amazon.com/>
2. In the region menu at the top right, choose your region (for example **US West (Oregon) us-west-2**).
3. In the search box at the top, type `VPC` and open **VPC**.
4. In the left menu, click **Your VPCs**.
5. Look for a row whose **Default VPC** column says **Yes**.

If there is one, go to Part 2. If there is none (some organizations delete it):

- Click **Actions** (top right of the list) → **Create default VPC** → **Create default VPC**. This takes a few seconds.
- If your organization does not allow a default VPC, stop here and ask for help: the Packer template then needs subnet settings added.

> Write your region here: `____________________`

---

## Part 2. Add GitHub as an identity provider in IAM

This tells AWS to accept identity tokens signed by GitHub Actions. It is done once per AWS account. If it already exists (someone set up another repository this way), skip to Part 3.

1. In the search box at the top, type `IAM` and open **IAM**.
2. In the left menu, click **Identity providers**.
3. If the list already has a provider named `token.actions.githubusercontent.com`, skip to Part 3.
4. Click **Add provider**.
5. **Provider type**: select **OpenID Connect**.
6. **Provider URL**: enter exactly
   ```
   https://token.actions.githubusercontent.com
   ```
   (Older versions of the console show a **Get thumbprint** button here; click it if you see it.)
7. **Audience**: enter exactly
   ```
   sts.amazonaws.com
   ```
8. Click **Add provider** at the bottom.

The provider now appears in the list.

---

## Part 3. Create the permissions policy

A policy is the list of actions the role may perform. This one allows only the EC2 actions that Packer needs to build an AMI, plus the actions the workflow uses to delete older Arras AMIs and their snapshots. It allows no access to S3, IAM, billing, or other services.

1. In IAM, click **Policies** in the left menu.
2. Click **Create policy**.
3. At **Policy editor**, click the **JSON** button (next to **Visual**).
4. Select all the text in the editor and delete it.
5. Paste the following text exactly:

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "PackerAmazonEbsBuilder",
         "Effect": "Allow",
         "Action": [
           "ec2:AttachVolume",
           "ec2:AuthorizeSecurityGroupIngress",
           "ec2:CopyImage",
           "ec2:CreateImage",
           "ec2:CreateKeyPair",
           "ec2:CreateSecurityGroup",
           "ec2:CreateSnapshot",
           "ec2:CreateTags",
           "ec2:CreateVolume",
           "ec2:DeleteKeyPair",
           "ec2:DeleteSecurityGroup",
           "ec2:DeleteSnapshot",
           "ec2:DeleteVolume",
           "ec2:DeregisterImage",
           "ec2:DescribeImageAttribute",
           "ec2:DescribeImages",
           "ec2:DescribeInstances",
           "ec2:DescribeInstanceStatus",
           "ec2:DescribeInstanceTypeOfferings",
           "ec2:DescribeKeyPairs",
           "ec2:DescribeRegions",
           "ec2:DescribeSecurityGroups",
           "ec2:DescribeSnapshots",
           "ec2:DescribeSubnets",
           "ec2:DescribeTags",
           "ec2:DescribeVolumes",
           "ec2:DescribeVpcs",
           "ec2:DetachVolume",
           "ec2:GetPasswordData",
           "ec2:ModifyImageAttribute",
           "ec2:ModifyInstanceAttribute",
           "ec2:ModifySnapshotAttribute",
           "ec2:RegisterImage",
           "ec2:RunInstances",
           "ec2:StopInstances",
           "ec2:TerminateInstances"
         ],
         "Resource": "*"
       }
     ]
   }
   ```

6. Click **Next**.
7. **Policy name**: `arras-ec2-image-builder`. **Description** (optional): `Packer AMI builds for arras-energy/arras`.
8. Click **Create policy**.

> **Note:** `"Resource": "*"` means these EC2 actions are allowed on any EC2 resource in the account. The role in Part 4 can only be used by the `main` branch of `arras-energy/arras`, which limits who can use it. If your organization requires tighter limits (for example, one region only), an AWS administrator can add conditions later; the build works the same.

---

## Part 4. Create the IAM role that GitHub uses

1. In IAM, click **Roles** in the left menu.
2. Click **Create role**.
3. **Trusted entity type**: select **Web identity**.
4. **Identity provider**: select `token.actions.githubusercontent.com`.
5. **Audience**: select `sts.amazonaws.com`.
6. The console now shows GitHub fields. Fill them in:

   | Field | Value |
   |---|---|
   | GitHub organization | `arras-energy` |
   | GitHub repository | `arras` |
   | GitHub branch | `main` |

   If your console does not show these fields, leave them; you set the same limits in step 13. The console fields write the older `repo:arras-energy/arras` form, which does not match this repository; step 13 replaces it.
7. Click **Next**.
8. On **Add permissions**, type `arras-ec2-image-builder` in the search box, tick the box next to that policy, and click **Next**.
9. **Role name**: `arras-ec2-image-builder`. **Description**: `GitHub Actions EC2 image builds for arras-energy/arras`.
10. Click **Create role**.
11. In the list of roles, click **arras-ec2-image-builder** to open it.
12. Click the **Trust relationships** tab, then **Edit trust policy**.
13. Replace all the text with the following. Change `123456789012` to your 12-digit Account ID (it appears once):

    ```json
    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Effect": "Allow",
          "Principal": {
            "Federated": "arn:aws:iam::123456789012:oidc-provider/token.actions.githubusercontent.com"
          },
          "Action": "sts:AssumeRoleWithWebIdentity",
          "Condition": {
            "StringEquals": {
              "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
              "token.actions.githubusercontent.com:sub": "repo:arras-energy@118282969/arras@1330987296:ref:refs/heads/main"
            }
          }
        }
      ]
    }
    ```

14. Click **Update policy**.

**What this means:** only workflow runs of the repository `arras-energy/arras` on the branch `main` can use this role. Pull request runs and forks cannot. (The workflow's automatic builds after Docker pushes, and manual runs started from `main`, both run on `main`.)

> **About the `sub` line:** `arras-energy/arras` uses GitHub's *immutable subject* format, so GitHub identifies runs as
>
> ```
> repo:arras-energy@118282969/arras@1330987296:ref:refs/heads/main
> ```
>
> where `118282969` is the ID of the `arras-energy` organization and `1330987296` the ID of the `arras` repository. (Repositories without this setting use `repo:arras-energy/arras:ref:refs/heads/main`.) To see which format a repository uses, run on a computer with the GitHub CLI:
>
> ```bash
> gh api repos/arras-energy/arras/actions/oidc/customization/sub
> ```
>
> `"use_immutable_subject": true`, with `"sub_claim_prefix"`, means the immutable format; the `sub` line must start with that prefix.

15. Still on the role page, find **ARN** in the **Summary** box at the top. Click the copy icon next to it. It looks like `arn:aws:iam::123456789012:role/arras-ec2-image-builder`.

> Write the role ARN here: `______________________________________________`

Optional: on the **Permissions** tab of the role you can confirm that only `arras-ec2-image-builder` is attached.

---

## Part 5. Make the Docker image package public (GitHub)

The temporary build instance downloads `ghcr.io/arras-energy/arras` without logging in, so the package must be public. This was also a follow-up step for PR #149. Skip this part if it is already public.

1. Open <https://github.com/orgs/arras-energy/packages>.
2. Click the package **arras**. If the package page shows **Public** next to its name, skip to Part 6.
3. On the right side of the package page, click **Package settings**.
4. Scroll to **Danger Zone** and click **Change visibility**.
5. Select **Public**, type the package name (`arras`) to confirm, and click **I understand the consequences, change package visibility**.

If **Public** cannot be selected, the organization does not allow public packages yet:

1. Open <https://github.com/organizations/arras-energy/settings/packages>.
2. Under **Package creation**, tick **Public** and click **Save**.
3. Repeat steps 1 to 5 above.

**Check:** in a terminal on any computer with Docker, this should download the image without `docker login`:

```bash
docker pull ghcr.io/arras-energy/arras:latest
```

---

## Part 6. Set the repository variables (GitHub)

These are **variables**, not secrets: none of them is a password. The role ARN only works for runs on `main` of this repository (Part 4).

1. Open <https://github.com/arras-energy/arras/settings/variables/actions> (or: repository → **Settings** → **Secrets and variables** → **Actions** → **Variables** tab).
2. Click **New repository variable** and add each of these:

| Name | Required | Value |
|---|---|---|
| `AWS_ROLE_ARN` | **yes** | The role ARN from Part 4 step 15, e.g. `arn:aws:iam::123456789012:role/arras-ec2-image-builder`. While this variable is missing, the workflow skips the build job. |
| `AWS_REGION` | no (default `us-west-2`) | Your region from Part 1, e.g. `us-east-1`. |
| `EC2_KEEP_AMIS` | no (default `3`) | How many Arras AMIs to keep, e.g. `5`. After each build, older AMIs tagged `Application=arras`, and their snapshots, are deleted. Use at least `1`. |
| `EC2_AMI_USERS` | no (default: none) | Other AWS account IDs that may launch the AMIs, comma-separated, e.g. `111122223333,444455556666`. Leave unset if only your own account will use them. |

Spell the names exactly as shown (capital letters, underscores).

---

## Part 7. Merge PR #151 and run the first build

GitHub only offers **Run workflow** for workflows that are on the `main` branch, so merge first.

1. Open <https://github.com/arras-energy/arras/pull/151> and merge it. Merging does not start a build by itself, because the PR does not change the Docker image. (Later merges that change the image start a build automatically after the **Docker** workflow succeeds.)
2. Open <https://github.com/arras-energy/arras/actions/workflows/ec2.yaml>.
3. Click **Run workflow** (right side). Leave **Use workflow from** as **Branch: main** and the image tag as `latest`. Click the green **Run workflow** button.
4. Refresh the page after a few seconds and click the new run.
5. Click the **build** job to watch it. The steps are:
   - **AWS credentials**: GitHub obtains temporary credentials for the role.
   - **Build the AMI**: Packer starts a `t3.small` instance named `packer-arras`, installs Docker and the Arras image, and creates the AMI. This step usually takes 8 to 15 minutes.
   - **Summary**: the AMI ID appears on the run's summary page.
   - **Remove older AMIs**: nothing to delete on the first run.
6. When the run shows a green check, open the run's **Summary** page and note the AMI ID (`ami-...`).

> Write the AMI ID here: `____________________`

If the run fails, see Part 9.

---

## Part 8. Launch a test instance and open the page

This step checks that the AMI works. It is not needed for the workflow; skip it if someone else will launch instances.

### 8a. Create a key pair

Needed to log in with SSH, if you do not have one in this region.

1. In the AWS console (in your region), search `EC2` and open **EC2**.
2. Left menu: **Network & Security** → **Key Pairs** → **Create key pair**.
3. **Name**: `arras-test`. **Type**: ED25519. **Format**: `.pem` (Mac/Linux, or Windows with OpenSSH) or `.ppk` (PuTTY).
4. Click **Create key pair**. The browser downloads the private key file. Keep it; AWS does not keep a copy.
5. On Mac/Linux, in a terminal:
   ```bash
   chmod 400 ~/Downloads/arras-test.pem
   ```

### 8b. Launch an instance from the AMI

1. EC2 left menu: **Images** → **AMIs**. Make sure the filter at the top says **Owned by me**. Select the AMI named `arras-<date>-<commit>`.
2. Click **Launch instance from AMI**.
3. **Name**: `arras-test`.
4. **Instance type**: `t3.small` (2 GB of memory; `t3.medium` for larger models).
5. **Key pair**: `arras-test`.
6. **Network settings**: click **Edit**.
   - **Auto-assign public IP**: Enable.
   - **Firewall (security groups)**: **Create security group**.
   - **Security group name**: `arras-test`.
   - The first rule is SSH (port 22). Set **Source type** to **My IP**.
   - Click **Add security group rule**: **Type** Custom TCP, **Port range** `8070-8090`, **Source type** My IP.

   These ports carry the Arras page and the module editors. The page uses plain HTTP (no encryption), so do not choose **Anywhere**.
7. **Storage**: leave the default (16 GiB gp3).
8. Click **Launch instance**, then **View all instances**.

### 8c. Open the page

1. Wait until **Instance state** is **Running** and **Status check** shows **2/2 checks passed** (2 to 3 minutes).
2. Select the instance and copy its **Public IPv4 DNS** name.
3. Log in. On Mac/Linux:
   ```bash
   ssh -i ~/Downloads/arras-test.pem ubuntu@<Public IPv4 DNS>
   ```
   Type `yes` if asked about the host key.
4. The login message lists the Arras commands. Show the page address:
   ```bash
   sudo cat /etc/arras/url
   ```
   It looks like `http://ec2-xx-xx-xx-xx.us-west-2.compute.amazonaws.com:8070/?token=...`
5. Paste that address into your browser. The Arras Energy page opens. The token in the address is the password of this server: share it only with people who should use this instance.
6. Other useful commands on the instance:

   | Command | Purpose |
   |---|---|
   | `systemctl status arras` | service state |
   | `journalctl -u arras -f` | server output (Ctrl-C to stop) |
   | `sudo systemctl restart arras` | restart the server |
   | `ls /var/lib/arras/projects` | projects saved by the page |

7. When done testing: EC2 → **Instances** → select `arras-test` → **Instance state** → **Terminate (delete) instance**. Projects on the instance are deleted with it.

If your IP address changes (for example on another network), edit the security group's inbound rules and choose **My IP** again.

---

## Part 9. Costs, cleanup, and troubleshooting

### Costs

Check current AWS prices for your region.

- Each build runs a `t3.small` instance for about 10 to 15 minutes: a few cents.
- Each kept AMI stores an EBS snapshot of the used part of its 16 GiB disk; with `EC2_KEEP_AMIS=3` this is usually under a few dollars a month.
- Test instances cost money while running, and their disks while they exist. Terminate them when done.
- Optional: set a budget alert in **Billing and Cost Management** → **Budgets** → **Create budget** → **Monthly cost budget**.

### Turning builds off and removing everything

- **To turn the automatic builds off:** delete the `AWS_ROLE_ARN` variable (Part 6). The build job is then skipped; nothing fails.
- **To remove everything:** delete the AMIs (EC2 → **AMIs** → **Actions** → **Deregister AMI**) and their snapshots (EC2 → **Snapshots**, tag `Application` = `arras`), the role and policy `arras-ec2-image-builder` (IAM), and, if nothing else uses it, the identity provider `token.actions.githubusercontent.com`.

### Troubleshooting

Look at the failed step of the **build** job.

**`Not authorized to perform sts:AssumeRoleWithWebIdentity`**

- The trust policy (Part 4 step 13) has a wrong Account ID, its `sub` line does not match what GitHub sends (see *About the `sub` line* in Part 4; this repository needs `repo:arras-energy@118282969/arras@1330987296:ref:refs/heads/main`), or the run was started from a branch other than `main`.
- The identity provider (Part 2) is missing, or its audience is not `sts.amazonaws.com`.
- `AWS_ROLE_ARN` has a typo or extra spaces.

**`Could not load credentials`, or the build job shows as skipped**

- `AWS_ROLE_ARN` is not set, or is set as a secret instead of a variable (it must be on the **Variables** tab).

**`UnauthorizedOperation` or `You are not authorized to perform this operation` during *Build the AMI***

- The policy (Part 3) is not attached to the role, or the JSON was changed. The message names the missing action; add it to the policy. An organization-wide rule (Service Control Policy) can also block it; ask your AWS organization administrator.

**`No default VPC for this user` or `VPCIdNotSpecified`**

- The region has no default VPC; see Part 1.

**`VcpuLimitExceeded` or `InstanceLimitExceeded`**

- The account's EC2 limits are too low (common in new accounts). Open **Service Quotas** → **Amazon EC2** → **Running On-Demand Standard (A, C, D, H, I, M, R, T, Z) instances** and request an increase to at least 4 vCPUs.

**`Error response from daemon: ... unauthorized` or `denied` in the Packer output, when pulling `ghcr.io/arras-energy/arras`**

- The package is not public; see Part 5.

**`manifest unknown` or `not found` for `ghcr.io/arras-energy/arras:sha-...`**

- The Docker workflow did not push that tag. Run the **EC2 image** workflow by hand with the tag `latest`.

**Timeout waiting for SSH**

- A security rule in your account blocks inbound SSH to the temporary `packer_...` security group, or the default VPC's subnets do not assign public IP addresses. Check **VPC** → **Subnets**: the default subnets should have **Auto-assign public IPv4 address** = Yes.

**The page does not open in the browser (Part 8)**

- The security group does not allow ports 8070–8090 from your current IP address, or `sudo systemctl status arras` shows the service is not running; `journalctl -u arras` shows why.