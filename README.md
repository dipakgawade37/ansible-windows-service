# Ansible Windows Service Management

This project restarts a specified Windows service using `ansible.windows.win_service` and prints the registered output from the service.

## Directory Structure

```text
ansible-windows-service/
├── ansible.cfg
├── README.md
├── inventory/
│   └── hosts.ini
├── group_vars/
│   └── windows_servers.yml
└── playbooks/
    └── restart_service.yml
```

## Prerequisites

1. Install the `ansible.windows` collection on your control node:
   ```bash
   ansible-galaxy collection install ansible.windows
   ```
2. Ensure `pywinrm` is installed in your Python environment:
   ```bash
   pip install pywinrm
   ```
3. Configure WinRM on target Windows servers and update `inventory/hosts.ini` and `group_vars/windows_servers.yml` with your actual host IPs, credentials, and desired `target_service_name`.

## Usage

Run the playbook from the root directory:

```bash
ansible-playbook playbooks/restart_service.yml
```

To override the target service at runtime without editing `group_vars`:

```bash
ansible-playbook playbooks/restart_service.yml -e "target_service_name=W32Time"
```
