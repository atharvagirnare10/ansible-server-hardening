# Automated Linux Server Setup & Security Hardening (Ansible + AWS)

> Turn a brand-new, default Linux server into a secure, ready-to-use one with a single command, the same way every time.

![Ansible](https://img.shields.io/badge/Ansible-automation-black?logo=ansible)
![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04-E95420?logo=ubuntu&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-EC2-FF9900?logo=amazonaws&logoColor=white)
![ansible-lint](https://img.shields.io/badge/ansible--lint-passing-brightgreen)

---

## 1. The problem, in plain words

When a company gets a new server, an admin usually logs in and types commands by hand: create users, lock down SSH, turn on the firewall, install tools.

That causes real problems:

| Problem | What goes wrong |
|---|---|
| **It's slow** | 10 servers means doing the same work 10 times |
| **Servers end up different** | One admin forgets the firewall, another skips a step |
| **Mistakes become security holes** | A forgotten setting (like root login) can get a server hacked |
| **Nothing is documented** | No one knows exactly how a server was set up |

## 2. What this project does

I wrote the setup steps **once, as code**, using **Ansible**. Now one command configures any new server:

```
Fresh Ubuntu/RHEL server  ──►  ansible-playbook site.yml  ──►  Secure, consistent server
```

Run it on 1 server or 100. The result is identical. Run it twice and the second run changes nothing (this is called **idempotency**), because Ansible only fixes what is different.

## 3. What gets configured

The project is split into four small, reusable parts called **roles**:

### Role 1: `common` (the basics)
- Installs useful tools: `curl`, `vim`, `git`, `htop`, `unzip`, `chrony`
- Sets the timezone (default UTC)
- Turns on time sync so logs and certificates have accurate timestamps

### Role 2: `users` (who can log in)
- Creates an admin user (`devops` by default)
- Installs that user's **SSH public key**, so they can log in without a password
- Adds them to the `sudo` group (Ubuntu) or `wheel` group (RHEL) for admin rights

### Role 3: `ssh_hardening` (lock the front door)
Writes a secure SSH configuration:

| Setting | Why it matters |
|---|---|
| `PermitRootLogin no` | Attackers can't target the `root` account |
| `PasswordAuthentication no` | Stops password-guessing (brute-force) attacks |
| `PubkeyAuthentication yes` | Only people holding the private key get in |
| `AllowUsers ...` | Only named users may log in at all |
| `MaxAuthTries 3` | Limits guesses per connection |
| `LoginGraceTime 30` | Idle, unauthenticated connections are dropped quickly |
| `X11Forwarding no` | Disables an unneeded feature (smaller attack surface) |
| `ClientAliveInterval/CountMax` | Disconnects dead or abandoned sessions |

### Role 4: `firewall` (control the traffic)
- **Ubuntu/Debian:** uses `ufw`
- **RHEL/Rocky/Alma:** uses `firewalld`
- Blocks **all incoming traffic by default** and opens only the ports you list (default: 22 for SSH)

## 4. Safety features (so it can't lock you out)

Hardening SSH is risky: one wrong setting and you can lose access to your own server. So the project protects itself:

1. **Key check:** refuses to disable passwords if your SSH key is still the `REPLACE_ME` placeholder.
2. **Lockout check:** refuses to run if the user you're connecting as would be blocked by `AllowUsers`.
3. **Config validation:** the SSH config is tested with `sshd -t` and the sudoers file with `visudo -cf` *before* being applied, so a typo can't break the server.
4. **Safe firewall order:** the SSH rule is added *before* the firewall is switched on, so your current session isn't cut off.
5. **Drop-in file named `00-hardening.conf`:** SSH reads the first matching setting, and Ubuntu cloud images ship a `50-cloud-init.conf` that allows passwords. Naming ours `00-` makes sure ours wins.

## 5. Project structure

```
ansible-server-hardening/
├── ansible.cfg                  # Ansible settings
├── site.yml                     # Main playbook: runs all roles in order
├── verify.yml                   # Checks that hardening really worked
├── requirements.yml             # Ansible collections needed
├── inventory/
│   └── hosts.ini.example        # Template: your server's IP and login user
├── group_vars/
│   └── all.yml                  # The ONLY file you edit: users, keys, ports
└── roles/
    ├── common/                  # Packages, timezone, time sync
    ├── users/                   # Admin users, SSH keys, sudo
    ├── ssh_hardening/           # Secure SSH config
    └── firewall/                # ufw / firewalld
```

## 6. How it works (the flow)

```
   Your laptop                                   AWS EC2 server
 ┌─────────────┐        SSH (port 22)          ┌──────────────────┐
 │   Ansible   │ ────────────────────────────► │  Ubuntu 24.04    │
 │  (playbook) │                               │                  │
 └─────────────┘                               │  1. common       │
                                               │  2. users        │
 Order matters:                                │  3. ssh_hardening│
 users run BEFORE ssh_hardening,               │  4. firewall     │
 firewall runs LAST.                           └──────────────────┘
```

## 7. Tech stack

| Technology | Used for |
|---|---|
| **Ansible** | Automation engine |
| **YAML** | Playbooks, roles, variables |
| **Jinja2** | Builds the SSH config file from variables |
| **Linux (Ubuntu / RHEL family)** | The servers being configured |
| **OpenSSH** | Secure remote login, the thing being hardened |
| **ufw / firewalld** | Host firewalls |
| **AWS EC2** | Where I tested it (t3.micro) |
| **ansible-lint** | Checks code quality (passes the strictest "production" profile) |
| **Git / GitHub** | Version control |

## 7a. Requirements

- A laptop with **Python 3** and **pip** (Windows users: use **WSL**)
- An **AWS account** (the Free plan works) or any other VM
- An **SSH key pair** for your admin user

## 8. How to run it

### Step 1: Create the admin user's SSH key
```bash
ssh-keygen -t ed25519 -f ~/.ssh/devops_key
cat ~/.ssh/devops_key.pub        # copy this line
```

### Step 2: Launch a practice server on AWS
In the EC2 console: **Ubuntu Server 24.04 LTS**, instance type **t3.micro**, create a new key pair (`.pem`), and allow **SSH only from "My IP"** in the security group.

Test that you can log in:
```bash
chmod 400 aws-lab.pem
ssh -i aws-lab.pem ubuntu@<SERVER_IP>
```

### Step 3: Install Ansible
```bash
pip install ansible
git clone <this-repo> && cd ansible-server-hardening
ansible-galaxy collection install -r requirements.yml
```

### Step 4: Configure
```bash
cp inventory/hosts.ini.example inventory/hosts.ini
```

Edit `inventory/hosts.ini`:
```ini
[servers]
web01 ansible_host=<SERVER_IP>

[servers:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=~/path/to/aws-lab.pem
```

Edit `group_vars/all.yml`:
```yaml
admin_users:
  - name: devops
    ssh_public_key: "<paste the line from Step 1>"

ssh_extra_allowed_users:
  - ubuntu        # lets Ansible keep connecting as the cloud user
```

### Step 5: Test, preview, apply
```bash
ansible all -m ping                        # can Ansible reach the server?
ansible-playbook site.yml --check --diff   # dry run: shows changes, changes nothing
ansible-playbook site.yml                  # apply for real
```
Success looks like `failed=0` in the final summary.

### Step 6: Verify
```bash
ansible-playbook verify.yml
```
Expected: **"SSH is hardened"** and **"Firewall is active"**.

## 9. Results: proof it works

| Test | Command | Expected result |
|---|---|---|
| Admin login with key | `ssh -i ~/.ssh/devops_key devops@<IP>` | ✅ Works |
| Root login | `ssh -i ~/.ssh/devops_key root@<IP>` | ❌ Permission denied |
| Password login | `ssh -o PubkeyAuthentication=no devops@<IP>` | ❌ Permission denied (publickey) |
| Run playbook a 2nd time | `ansible-playbook site.yml` | `changed=0` (idempotent) |
| Verify playbook | `ansible-playbook verify.yml` | ✅ All checks pass |

**Screenshots:**

<!-- Add your own screenshots here -->
- `docs/01-first-run.png`: first playbook run
- `docs/02-verify-pass.png`: verify.yml passing
- `docs/03-root-rejected.png`: root and password login rejected
- `docs/04-second-run-changed0.png`: idempotent second run

## 10. Design decisions (and why)

- **Drop-in file instead of editing `sshd_config`:** survives package upgrades and is easy to remove.
- **Roles instead of one long playbook:** each job is separate, reusable, and easier to test.
- **One config file (`group_vars/all.yml`):** change users, keys and ports without touching any code.
- **Works on two OS families:** the same variables drive `ufw` on Ubuntu and `firewalld` on RHEL.
- **Passwordless sudo for the admin group:** key-only users have no password to type. Fine for labs; a production setup should use a stricter policy.
- **SSH stays on port 22:** a custom port on RHEL would also need an SELinux port label.

## 11. Troubleshooting

| Problem | Fix |
|---|---|
| `Connection timed out` | Your home IP changed. Update the AWS security group SSH rule to "My IP". |
| `Permission denied (publickey)` | Run `chmod 400` on the `.pem` file; check the path in `hosts.ini`. |
| Assertion failed: `REPLACE_ME` | Paste your real public key into `group_vars/all.yml`. |
| Assertion failed: "locked out" | Add your login user (e.g. `ubuntu`) to `ssh_extra_allowed_users`. |
| Opened port 80/443 but site not reachable | Open it in **both** `firewall_allowed_tcp_ports` and the AWS Security Group. |

## 12. Cleanup

To avoid AWS charges, **terminate the EC2 instance** when you're done (EC2 console → Instance state → Terminate).

## 13. What I learned

- How SSH really works: keys, `AllowUsers`, and why config order matters (first match wins)
- The difference between a host firewall (`ufw`/`firewalld`) and the AWS Security Group
- How to make automation **safe** (validation and lockout checks) and **idempotent**
- Writing reusable Ansible roles that support more than one Linux family
- Using `ansible-lint` to keep code to professional standards

## 14. Limitations and roadmap

**Current limitations**
- Tested end-to-end on Ubuntu 24.04 (AWS EC2); the RHEL-family code paths are written but not yet tested on a live server
- Passwordless sudo is a lab-level choice
- Server creation is still manual (done in the AWS console)

**Next steps**
- [ ] **Terraform:** create the EC2 instance and security group automatically
- [ ] **fail2ban** and **unattended security updates**
- [ ] **GitHub Actions:** run `ansible-lint` on every push
- [ ] **Molecule + Docker:** automated tests for each role
- [ ] **Monitoring:** Prometheus + Grafana or CloudWatch alerts

## 15. Security note

Never commit private keys (`*.pem`, `devops_key`) or your real `inventory/hosts.ini`. The included `.gitignore` already excludes them. Only **public** keys belong in this repository.

---

**Author:** *Atharva Girnare*
