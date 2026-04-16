# Ansible Nginx Deployment Repository

## Overview

This repository contains an Ansible project that installs and configures Nginx on a target Ubuntu host.

The repository is designed to run both locally and from an Azure DevOps pipeline. It includes:
- a main playbook (`playbook.yaml`)
- inventory configuration for target hosts (`inventories/dev/hosts`)
- reusable roles (`roles/common` and `roles/nginx`)
- Azure DevOps pipeline definition (`azure-pipelines.yml`)
- Python requirements for Ansible tooling (`requirement.txt`)

## Repository Structure

- `playbook.yaml` — main playbook that applies `common` and `nginx` roles
- `inventories/dev/hosts` — inventory with the target `webservers` group
- `ansible.cfg` — Ansible config with default inventory, remote user, and settings
- `roles/common/tasks/main.yaml` — installs common packages
- `roles/nginx/tasks/main.yaml` — installs Nginx
- `roles/nginx/handlers/main.yaml` — starts and enables Nginx service
- `azure-pipelines.yml` — Azure DevOps pipeline for install, lint, dry run, approval, and deploy
- `requirement.txt` — Python packages required for the pipeline

## Requirements

- `python3`
- `pip` or `python3 -m pip`
- `ansible` installed on the control host or CI agent
- `ansible-lint` for lint validation
- Azure DevOps access and a pipeline agent for CI/CD
- A host reachable over SSH with password authentication enabled

## Setup and Local Execution

1. Clone the repository:

```bash
git clone <repo-url>
cd Ansible-Repo
```

2. Install the required Python packages:

```bash
python3 -m pip install --user -r requirement.txt
```

3. Verify your inventory and SSH user in `inventories/dev/hosts`:

```ini
[webservers]
20.219.143.9

[webservers:vars]
ansible_ssh_user=azureadmin
ansible_connection=ssh
```

4. Run the playbook with password authentication:

```bash
ANSIBLE_PASSWORD="<your-password>" ansible-playbook playbook.yaml -i inventories/dev/hosts
```

> If `ansible.cfg` is present and points to `inventories/dev/hosts`, the `-i` option is optional.

## What the Playbook Does

The playbook runs on hosts in the `webservers` group and performs:
- `roles/common`
  - updates apt cache
  - installs `git`, `vim`, `curl`, `unzip`, `wget`, `net-tools`, and `iputils-ping`
- `roles/nginx`
  - installs `nginx`
  - starts and enables the `nginx` service

## Azure DevOps Pipeline

The pipeline defined in `azure-pipelines.yml` performs the following:

1. **Install Requirements**
   - installs Ansible and ansible-lint from `requirement.txt`
2. **Lint Playbook**
   - runs `ansible-lint` and generates a JSON report at `lint-report.json`
3. **Publish Lint Report**
   - publishes `lint-report.json` as a pipeline artifact
4. **Dry Run**
   - executes the playbook with `--check` to validate changes without applying them
5. **Manual Approval**
   - waits for approval before deployment when the branch is `main`
6. **Deploy**
   - applies the playbook to the target host

### Pipeline Secrets

The pipeline uses the Azure DevOps variable group `my-variable-group` and expects a secret named `vm_password`.

The password is exposed inside the pipeline as:

```yaml
env:
  ANSIBLE_PASSWORD: $(vm_password)
```

and then passed to Ansible as:

```bash
ansible-playbook playbook.yaml -e "ansible_password=$ANSIBLE_PASSWORD"
```

## Lint Report

`ansible-lint` is configured to write a JSON report to `lint-report.json`.
The pipeline publishes this file so you can review lint issues after each run.

## Notes

- Ensure the target VM allows SSH password authentication for `azureadmin`.
- The pipeline uses `python3 -m pip install --break-system-packages -r requirement.txt` to avoid Debian/Ubuntu package restrictions.
- If needed, update inventory and host variables in `inventories/dev/hosts`.

## Contributing

To contribute:
- open issues for bugs or improvements
- submit pull requests for changes to roles, inventory, or pipeline
- keep playbook logic simple and reusable
- follow Ansible best practices and lint rules

## Useful Commands

```bash
python3 -m pip install --user -r requirement.txt
export PATH="$HOME/.local/bin:$PATH"
ansible-lint playbook.yaml
ansible-playbook playbook.yaml -i inventories/dev/hosts -e "ansible_password=$ANSIBLE_PASSWORD"
```
