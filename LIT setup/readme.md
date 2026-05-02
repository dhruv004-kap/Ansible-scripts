# LITranscriber – Ansible Setup

## Prerequisites

```bash
pip install ansible
```

## Files

| File | Purpose |
|---|---|
| `inventory.ini` | Target server(s) |
| `vars.yml` | All configurable values (tokens, paths, repo URL) |
| `playbook.yml` | Main automation playbook |

## Quick Start

**1. Fill in your values:**

Edit `inventory.ini` → set `ansible_host` and `ansible_ssh_private_key_file`.

Edit `vars.yml` → set `git_repo_url` and `hf_token`.

**2. (Optional) Encrypt the vars file with Ansible Vault so secrets aren't in plaintext:**

```bash
ansible-vault encrypt vars.yml
```

**3. Run the playbook:**

```bash
# Plain run
ansible-playbook -i inventory.ini playbook.yml

# With vault-encrypted vars
ansible-playbook -i inventory.ini playbook.yml --ask-vault-pass

# Dry-run (check mode)
ansible-playbook -i inventory.ini playbook.yml --check
```

## Re-runs

The playbook is **idempotent** — safe to run multiple times:
- APT skips already-installed packages
- `uv` install is skipped if binary already exists
- Git won't overwrite local changes (`force: false`)
- Systemd tasks are skipped if services are already in the desired state

## Watching live logs after setup

SSH into the server and run:

```bash
journalctl -u litranscriber-gateway -f -e
journalctl -u litranscriber-worker -f -e
```