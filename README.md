# ansible_cloud

Playbooks to spin up and tear down cloud instances quickly, organized by provider.

```
aws/
  create_rhel_instance.yml      # RHEL (latest RHEL 9 by default), SSH ready
  create_windows_instance.yml   # Windows Server (2022 by default), WinRM + RDP ready
  delete_instance.yml           # terminate instance + its security group
  tasks/launch_instance.yml     # shared launch logic
  tasks/ensure_key_pair.yml     # make sure ec2key exists in the region
  tasks/record_instance.yml     # keep instances/aws.yml up to date
  vars/defaults.yml             # region, key pair, networking, tags, instances file
  vars/rhel.yml                 # RHEL profile (instance type, disk, ports, AMI filter)
  vars/windows.yml              # Windows profile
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

This project only creates and deletes instances; it has no inventory. Every instance created is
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
`aws/delete_instance.yml`, `gcp/create_rhel_instance.yml` and `gcp/delete_instance.yml` with
inventory `localhost`. Create playbooks publish `instance_name`, `instance_id`, `public_ip`,
`aws_region` (and `windows_admin_password` for Windows) with `set_stats` for later workflow nodes.
