# Ansible Server Provisioning & Hardening

One command turns a fresh Ubuntu or RHEL-family VM into a secured, consistently configured server.

**Problem solved:** servers set up by hand drift apart and pick up mistakes. This playbook makes setup repeatable and idempotent: run it ten times, get the same result.

## What it does

| Role | Does |
|---|---|
| `common` | Installs baseline packages, sets timezone, enables chrony time sync |
| `users` | Creates admin user(s), installs SSH keys, grants sudo via `sudo`/`wheel` group |
| `ssh_hardening` | Disables root login and password auth, limits `AllowUsers`, reduces `MaxAuthTries`, validates config with `sshd -t` before restarting |
| `firewall` | `ufw` on Debian/Ubuntu, `firewalld` on RHEL/Rocky/Alma. Default-deny inbound, opens only listed ports |

Safety features: asserts real SSH keys exist before disabling passwords, refuses to run if it would lock out the current login user, adds the SSH firewall rule *before* enabling the firewall.

## Quick start

```bash
git clone <this-repo> && cd ansible-server-hardening
pip install ansible
ansible-galaxy collection install -r requirements.yml

cp inventory/hosts.ini.example inventory/hosts.ini   # set your VM's IP and login user
# edit group_vars/all.yml: put YOUR public key under admin_users

ansible-playbook site.yml --check --diff   # dry run
ansible-playbook site.yml                  # apply
ansible-playbook verify.yml                # confirm hardening is in effect
```

**First-run note:** cloud images log you in as `ubuntu` / `ec2-user`. Either add that user to `ssh_extra_allowed_users`, or after the first run change `ansible_user` to your admin user (`devops`).

## Test safely

Use a throwaway VM: Multipass (`multipass launch 22.04`), VirtualBox/Vagrant, or an AWS free-tier t2/t3.micro. Keep a second terminal open on the first run in case of a mistake.

## Design decisions

- **Drop-in `00-hardening.conf`** instead of editing `sshd_config`: survives package upgrades, and the `00-` prefix wins over Ubuntu's `50-cloud-init.conf` (sshd is first-match-wins).
- **`validate:` on sshd and sudoers files**: a typo can't brick the server.
- **Passwordless sudo** is needed because key-only users have no password. Fine for labs; use a stricter policy in production.
- Keeps SSH on port 22. A custom port on RHEL also needs an SELinux port label.

## Roadmap

- [ ] Terraform to create the AWS VM and security group
- [ ] fail2ban, unattended security updates
- [ ] Molecule + Docker tests, GitHub Actions running `ansible-lint`
