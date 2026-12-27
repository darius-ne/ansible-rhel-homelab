# Ansible RHEL Homelab Setup

This Ansible playbook automates the initial setup and basic security configuration of RHEL 10 servers.

It prepares servers for use by making sure they are up to date, installing basic tools, enabling services, and improving remote access security.

## What the Playbook Does

- **Updates the system:** Installs available updates for the installed packages to the latest version.
- **Installs tools:** Includes common utilities like Vim, Git, Curl, Wget, Htop and Tmux.
- **Enables services:** Ensures chronyd and firewalld are enabled and running.
- **Configures firewall:** Permits SSH and Cockpit services.
- **Enables automatic updates:** Keeps the system up to date automatically.
- **Hardens SSH:** Disables password authentication, restricts failed login attempts and disables X11 forwarding.

## Usage
> [!IMPORTANT]
> Make sure your SSH key is copied to the server before running this playbook.

1. Clone the repo:
```bash
git clone https://github.com/darius-ne/ansible-rhel-homelab
cd ansible-rhel-homelab
```

2. Requires `ansible.posix` collection for `firewalld`:

```bash
ansible-galaxy collection install ansible.posix
```

3. Copy and modify your inventory:
```bash
cp inventory.ini.example inventory.ini
```

4. Perform dry-run and then run:

**Using `ansible-playbook`:**

```bash
ansible-playbook site.yml --check --diff -K
ansible-playbook site.yml -K
```

**Using `ansible-navigator`:**

```bash
ansible-navigator run site.yml --mode stdout --check --diff -K
ansible-navigator run site.yml --mode stdout -K
```
