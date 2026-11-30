# GitHub Actions Runner (self-hosted)

Ansible playbooks to maintain a self-hosted GitHub Actions runner on Linux. The setup provides manual cleanup of configured directories and files.

## Requirements

- Linux host with a self-hosted GitHub Actions runner installed as a systemd service
- Ansible control node with SSH access to the runner
- SSH user with sudo privileges on the target host
- Runner installed under `/home/runner/actions-runner` (adjust variables if different)
- `sudo` installed on the managed runner host.
- The SSH user must have permission to execute commands as root through `sudo`. Either:
  - Configure passwordless sudo for the user, or
  - Provide the user's sudo password when running Ansible with `--ask-become-pass` (`-K`).



## Layout

```text
inventory.example                   # copy to intentory and set the runner host and user

playbooks/
└── 01_gh_runner_cleanup.yml        # delete configured paths

vars/
└── runner-cleanup.yml          # runner settings and cleanup paths
```

## Variables

All Ansible variables live in `vars/runner-cleanup.yml`.

| Variable | Default | Purpose |
|----------|---------|---------|
| `cleanup_paths` | See configuration | Explicit list of paths deleted by the Ansible cleanup playbook |

## Usage

Run from this directory.

```bash
# Clean configured paths
ansible-playbook -i inventory playbooks/01_gh_runner_cleanup.yml
```

Target a specific runner:

```bash
ansible-playbook -i inventory playbooks/01_gh_runner_cleanup.yml --limit waterfox-runner
```

Override any variable for a single run with `-e`:

```bash
ansible-playbook -i inventory playbooks/01_gh_runner_cleanup.yml -e 'cleanup_paths=["/tmp/build-cache"]'
```

Prompt for sudo password with `-K`:
```bash
ansible-playbook -i inventory playbooks/01_gh_runner_cleanup.yml -K
```

Debug step by step (press `y` to go to the next step):

```bash
ansible-playbook -i inventory playbooks/01_gh_runner_cleanup.yml --step
```

## Notes

- `01_gh_runner_cleanup.yml` removes the configured paths themselves, including their contents.
- The runner account must have sufficient permissions to delete the configured paths.
- The Ansible cleanup playbook should only be executed when the runner is idle.
- Runner installation files, versioned `bin.*` and `externals.*` directories, and diagnostic logs are not touched by these cleanup mechanisms.
