# ansible_cloud

Playbooks to spin up and tear down cloud instances quickly, organized by provider.

```
aws/
  create_rhel_instance.yml      # RHEL (latest RHEL 9 by default), SSH ready
  create_windows_instance.yml   # Windows Server (2022 by default), WinRM + RDP ready
  delete_instance.yml           # terminate instance + its security group
  create_security_groups.yml    # create/update security groups from vars/security_groups.yml
  associate_elastic_ip.yml      # attach (or remove) an Elastic IP on an existing instance
  tasks/launch_instance.yml     # shared launch logic
  tasks/ensure_key_pair.yml     # make sure ec2key exists in the region
  tasks/record_instance.yml     # keep instances/aws.yml up to date
  tasks/select_network.yml      # VPC/subnet lookup used by create_security_groups.yml
  vars/defaults.yml             # region, key pair, networking, tags, instances file
  vars/rhel.yml                 # RHEL profile (instance type, disk, ports, AMI filter)
  vars/windows.yml              # Windows profile
  vars/security_groups.yml      # security groups and their inbound ports (incl. AAP 2.4)
gcp/
  create_rhel_instance.yml
  delete_instance.yml
instances/aws.yml               # record of created instances (generated, git-ignored)
```

## Setup

```bash
ansible-galaxy collection install -r collections/requirements.yml
pip install -r requirements.txt
```

AWS credentials come from the usual places (`AWS_PROFILE`, `AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY`,
or an AAP "Amazon Web Services" credential). Check them with `aws sts get-caller-identity`.

All instances use one key pair, `ec2key`, whose private key is `~/.ssh/ec2key.pem`. If the key pair
doesn't exist in the target region, its public key is imported automatically (and if the local file
doesn't exist either, a new RSA key is generated there). Keep that file safe: AWS cannot give it back.
For AAP, create a Machine credential with user `ec2-user` and the contents of `ec2key.pem`, and run
with `-e manage_key_pair=false` (the key pair already exists, and the private key isn't in the EE).

## AWS quick start

```bash
export AWS_PROFILE=<your-profile>

# RHEL
ansible-playbook aws/create_rhel_instance.yml
ssh -i ~/.ssh/ec2key.pem ec2-user@<public_ip>

# Windows
ansible-playbook aws/create_windows_instance.yml

# What exists right now
cat instances/aws.yml

# Clean up
ansible-playbook aws/delete_instance.yml -e instance_name=rhel-vm1
ansible-playbook aws/delete_instance.yml -e instance_name=windows-vm1
```

Create playbooks are idempotent on `instance_name`: running them again reuses the existing
instance instead of launching another one.

This project creates and deletes instances (plus standalone security groups and Elastic IPs);
it has no inventory. Every instance created is
recorded in `instances/aws.yml` (IP, instance ID, region, SSH command, or RDP/WinRM details and the
Administrator password for Windows), and the delete playbook removes its entry. To configure the
instances, use the other projects: **ansible_linux** for RHEL and **ansible_windows** for Windows.

## Finding and connecting to the instances

`instances/aws.yml` lists every instance this project created and still exists, for example:

```yaml
rhel-vm1:
  os: rhel
  instance_id: i-...
  public_ip: 203.0.113.10
  ssh: ssh -i ~/.ssh/ec2key.pem ec2-user@203.0.113.10
windows-vm1:
  os: windows
  public_ip: 203.0.113.20
  admin_user: Administrator
  admin_password: ...
  rdp: 203.0.113.20:3389
  winrm: https://203.0.113.20:5986/wsman
```

The file is git-ignored and readable only by you (mode 0600) because it holds Windows passwords.
Public IPs change if an instance is stopped and started; run the create playbook again to refresh
the record (it does not create a new instance).

**RHEL**: `ssh -i ~/.ssh/ec2key.pem ec2-user@<public_ip>`. To manage it from **ansible_linux**, add
the host there with:

```yaml
ansible_host: <public_ip>
ansible_user: ec2-user
ansible_ssh_private_key_file: ~/.ssh/ec2key.pem
```

In AAP, use a Machine credential with user `ec2-user` and the contents of `~/.ssh/ec2key.pem`.

**Windows**: RDP to `<public_ip>:3389` as `Administrator`. WinRM over HTTPS (5986) is enabled at first
boot with a self-signed certificate. To manage it from **ansible_windows**, add the host there with:

```yaml
ansible_host: <public_ip>
ansible_user: Administrator
ansible_password: <admin_password>   # keep it in Ansible Vault or an AAP Machine credential
ansible_connection: winrm
ansible_port: 5986
ansible_winrm_transport: ntlm
ansible_winrm_server_cert_validation: ignore
```

### Networking

By default instances go into a public subnet of the lab sandbox VPC, found by its Name tag
(`aws_vpc_name_filter`, default `*.opentlc.com`), so it works across lab variations without
hardcoding IDs. Pass `-e vpc_subnet_id=subnet-...` to pick a subnet yourself. If no matching VPC
exists, the region's default VPC is used.

### Common variables

| Variable | Default | Notes |
|---|---|---|
| `instance_name` | `rhel-vm1` / `windows-vm1` | EC2 `Name` tag; also names the security group (`<name>-sg`) |
| `aws_region` | `us-east-2` | AMIs are looked up per region, so any region works |
| `instance_type` | `t2.micro` / `t3.medium` | |
| `key_name` | `ec2key` | Existing EC2 key pair |
| `ssh_private_key_file` | `~/.ssh/<key_name>.pem` | Private key for `key_name` |
| `manage_key_pair` | `true` | Import/generate `key_name` in the region if missing |
| `rhel_version` | `9` | Picks the latest Red Hat AMI for that major version |
| `windows_version` | `2022` | `2016`, `2019`, `2022`, `2025` |
| `ami_id` | looked up | Pin a specific AMI |
| `windows_admin_password` | random | Set at first boot; printed at the end if generated |
| `root_volume_size` | `100` / `50` | GiB |
| `aws_vpc_name_filter` | `*.opentlc.com` | Name tag of the VPC to place instances in |
| `vpc_subnet_id` | public subnet of that VPC | Use a specific subnet |
| `aws_ingress_cidr` | `0.0.0.0/0` | Restrict to your IP, e.g. `203.0.113.10/32` |
| `aws_ingress_ports` | per OS profile | |
| `aws_tags` | `{}` | Extra tags for instance and security group |
| `instances_file` | `instances/aws.yml` | Where created instances are recorded |

Example:

```bash
ansible-playbook aws/create_windows_instance.yml \
  -e instance_name=win-demo -e aws_region=us-east-1 -e windows_version=2025 \
  -e windows_admin_password='S3cure-Passw0rd!' -e aws_ingress_cidr=$(curl -s ifconfig.me)/32
```

Windows takes 5–10 minutes before WinRM answers on 5986; the playbook waits for it. The
first-boot log is at `C:\Windows\Temp\ansible_cloud_userdata.log`.

## Security groups

`aws/create_security_groups.yml` creates or updates the security groups listed in
`aws/vars/security_groups.yml`. That one file holds all the groups (`aap24-sg` for Ansible
Automation Platform 2.4, plus commented-out `web-sg`/`app-sg` examples). Comment groups in or out
to choose which ones the playbook manages, and edit their ports there. The rules in AWS are replaced
with what the file lists, so ports you remove are closed (set `purge_rules: false` on a group to
only add rules). Commenting a group out leaves it in AWS as it is; set `state: absent` to delete
it. Outbound traffic is left as AWS creates it (all allowed). The groups go into the same VPC the
create playbooks use (see Networking), or pass `-e vpc_id=vpc-...`.

```yaml
security_groups:
  - name: web-sg
    description: Web servers
    ingress:
      - ports: [22]
        cidr: 203.0.113.10/32        # default: aws_ingress_cidr (0.0.0.0/0)
      - ports: [80, 443]
  - name: app-sg
    ingress:
      - ports: ["8000-8100"]         # quote ranges
      - ports: [53]
        proto: udp                   # tcp (default), udp, icmp, all
      - ports: [5432]
        group: web-sg                # from another group instead of a CIDR (list that group first)
  - name: old-sg
    state: absent                    # delete the group
```

```bash
ansible-playbook aws/create_security_groups.yml
ansible-playbook aws/create_security_groups.yml -e aws_region=us-east-1
```

AWS can't change a group's `description` after the group exists, so a changed description has no
effect. The playbook prints the group IDs and publishes them as `security_group_ids` (name → ID)
with `set_stats`. The create playbooks keep using their own `<instance_name>-sg` group, and
`delete_instance.yml` doesn't touch the groups made here.

### Attaching the groups to an instance

Pass `instance_id` (for example from `instances/aws.yml`) or `instance_name`. The groups are then
created in that instance's VPC and added to it:

```bash
# Add every group enabled in the file (except state: absent ones)
ansible-playbook aws/create_security_groups.yml -e instance_id=i-0123456789abcdef0

# Add only some of them
ansible-playbook aws/create_security_groups.yml -e instance_name=rhel-vm1 -e attach_security_groups=web-sg
ansible-playbook aws/create_security_groups.yml -e instance_name=rhel-vm1 -e '{"attach_security_groups": ["web-sg", "app-sg"]}'
```

- Groups are only added. Groups the instance already has, such as its `<instance_name>-sg`, stay.
  Running it again changes nothing. To take a group off, use the EC2 console (Actions → Security →
  Change security groups).
- The groups are set on the instance's primary network interface.
- AWS allows 5 security groups per network interface by default.
- A group attached to an instance can't be deleted with `state: absent` until it's taken off.

### Ansible Automation Platform 2.4

The `aap24-sg` group in `aws/vars/security_groups.yml` (enabled by default) has the ports from the AAP 2.4 Planning Guide
([Network ports and protocols](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.4/html/red_hat_ansible_automation_platform_planning_guide/ref-network-ports-protocols_planning))
and the [Hardening Guide](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.4/html-single/red_hat_ansible_automation_platform_hardening_guide/index):

| Port | Service | Open to |
|---|---|---|
| 22/tcp | SSH (installer, administration) | `aws_ingress_cidr` |
| 80, 443/tcp | Controller, private automation hub, EDA UI/API | `aws_ingress_cidr` |
| 27199/tcp | Receptor mesh (controller, execution and hop nodes) | members of `aap24-sg` only |
| 5432/tcp | PostgreSQL (controller, hub and EDA to the database) | members of `aap24-sg` only |

```bash
ansible-playbook aws/create_security_groups.yml -e instance_name=aap24 \
  -e aws_ingress_cidr=$(curl -s ifconfig.me)/32
```

Put every AAP node (controller, hub, EDA, database, execution and hop nodes) in `aap24-sg` so they
can reach each other on 27199 and 5432. The ports are the RPM installer defaults
(`nginx_https_port`, `receptor_listener_port`, `pg_port`). If you changed them in the installer
inventory, change them in the file too. The containerized installer uses different ports, so it
would need its own group.

## Elastic IPs

The public IP an instance gets at launch changes whenever the instance stops and starts.
`aws/associate_elastic_ip.yml` gives an existing instance a fixed one. Find the instance by ID (for
example the `instance_id` in `instances/aws.yml`) or by Name tag:

```bash
# Allocate a new Elastic IP and associate it
ansible-playbook aws/associate_elastic_ip.yml -e instance_id=i-0123456789abcdef0
ansible-playbook aws/associate_elastic_ip.yml -e instance_name=rhel-vm1

# Use an Elastic IP you already allocated
ansible-playbook aws/associate_elastic_ip.yml -e instance_id=i-... -e elastic_ip=203.0.113.25

# Remove it (and release it if this playbook allocated it)
ansible-playbook aws/associate_elastic_ip.yml -e instance_id=i-... -e eip_state=absent
```

- Running it again on an instance that already has an Elastic IP changes nothing. If you pass a
  different `elastic_ip`, it fails; remove the current one first.
- If the instance was created by this project, its entry in `instances/aws.yml` gets the new
  `public_ip`, `ssh`/`rdp`/`winrm` strings, `elastic_ip` and `eip_allocation_id`.
- Elastic IPs this playbook allocates are tagged `ManagedBy: ansible_cloud` and
  `Name: <instance>-eip`. Only those are released by `eip_state=absent`. One passed in with
  `elastic_ip` is just disassociated, so it stays in your account.
- After removal, AWS gives the instance a new automatic public IP (if its subnet assigns them).
- **Elastic IPs cost money while allocated, and `delete_instance.yml` doesn't release them.** Run
  this playbook with `-e eip_state=absent` before deleting the instance. Otherwise the address
  stays allocated, and you have to release it in the console or with
  `aws ec2 release-address --allocation-id eipalloc-...`.
- Published with `set_stats`: `instance_id`, `public_ip`, `elastic_ip`, `eip_allocation_id`.

## Troubleshooting

- **`InvalidClientTokenId`**: the AWS credentials expired; refresh them (`aws configure --profile ...`).
- **`ERROR! A worker was found in a dead state`** on macOS when connecting over WinRM: run with
  `export OBJC_DISABLE_INITIALIZE_FORK_SAFETY=YES`.
- **`EC2 key pair 'ec2key' exists ... but ~/.ssh/ec2key.pem is missing`**: copy the private key to
  `~/.ssh/ec2key.pem`, or delete the key pair in that region so it is imported again (only if no
  running instance depends on the old key).
- **Windows password unknown**: it is only known when the playbook created the instance. If
  `instances/aws.yml` was lost, delete and recreate the instance, or pass `windows_admin_password`
  when creating it so you choose it yourself.

## AAP

In AAP, `instances/aws.yml` is lost when the job finishes; use the `set_stats` data below instead.
Point job templates at `aws/create_rhel_instance.yml`, `aws/create_windows_instance.yml`,
`aws/delete_instance.yml`, `aws/create_security_groups.yml`, `aws/associate_elastic_ip.yml`,
`gcp/create_rhel_instance.yml` and `gcp/delete_instance.yml` with
inventory `localhost`. Create playbooks publish `instance_name`, `instance_id`, `public_ip`,
`aws_region` (and `windows_admin_password` for Windows) with `set_stats` for later workflow nodes.
