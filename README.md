# RHEL Security Baseline (Ansible)

An Ansible role that brings RHEL 8/9 servers (and Rocky or AlmaLinux) up to a hardened baseline, based on common CIS-style controls. Every setting is a variable, every area has a tag, and `--check --diff` shows exactly what will change before you apply it.

## Controls

| Area | What the role does |
|------|--------------------|
| **SSH** | Drop-in config validated with `sshd -t` before it is used: no root login, keys only, `AllowGroups`, short login grace, idle timeout, no forwarding, verbose logging, login banner. Non-standard ports are added to SELinux and firewalld. |
| **Firewall** | firewalld on, only listed services/ports open, `cockpit` and `dhcpv6-client` closed unless you list them. |
| **SELinux** | Enforcing with the targeted policy; warns when a reboot is needed to relabel. |
| **Kernel** | sysctl hardening: no IP forwarding or redirects, reverse-path filtering, SYN cookies, ASLR, restricted `dmesg`/kernel pointers/ptrace, no SUID core dumps. |
| **Auditing** | auditd rules for identity files, sudoers, sshd config, logins, time changes, kernel modules and privileged commands. sudo logs to `/var/log/sudo.log` (validated with `visudo`). |
| **Accounts** | pwquality (14 chars, 3 classes), faillock (5 attempts, 15 min), password ageing, umask 027, 15-minute idle shell timeout. |
| **Integrity** | AIDE database initialised once and checked daily. |
| **Updates** | dnf-automatic applies security errata only. |
| **Time** | Timezone and chrony with your NTP servers. |
| **Services** | Removes telnet/rsh/tftp/NIS servers; disables cups, avahi, rpcbind, bluetooth; masks Ctrl-Alt-Del. |

## Usage

```bash
ansible-galaxy collection install -r requirements.yml
cp inventory/hosts.example.yml inventory/hosts.yml

ansible-playbook site.yml --check --diff          # preview
ansible-playbook site.yml                         # apply
ansible-playbook site.yml --tags ssh,firewall     # one area only
```

Override defaults in `group_vars/` per server role, for example:

```yaml
# group_vars/web_servers.yml
rhel_baseline_firewall_services: [ssh, https]
rhel_baseline_ssh_allow_groups: [wheel, webadmins]
```

> Make sure your admin account is in an `AllowGroups` group and has an SSH key before applying, or you will lock yourself out. The role keeps your current session open; test a new login before closing it.

CI runs `ansible-playbook --syntax-check` and `ansible-lint` on every push.
