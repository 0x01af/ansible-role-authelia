# Ansible role for Authelia

An Ansible role for deploying and operating
* **Authelia** - an authentication and authorization server (IAM / IdP) with SSO and 2FA (more info here: https://www.authelia.com/)

> [!NOTE]
> It is mainly used by the project [Cloudia as foreman](https://github.com/0x01af/cloudia-4man) - but it's also usable by your own project.

## Deployment Options
This role can deploy and operate following options:
* Kubernetes Deployment with plain manifests (no Helm), single replica
  * Traefik ForwardAuth and OpenID Connect 1.0 provider
  * users in a file on a persistent volume, with self-service password change
  * SQLite (default) or an external PostgreSQL
  * TLS by cert-manager, backups by Longhorn

> [!IMPORTANT]
> Please configure the role by setting the corresponding variables in your inventory.

## Playbook Actions
The project **Cloudia as foreman** can control Ansible plays by setting variable `playbook_action`. This role provides tasks for following `playbook_action`:
| `playbook_action` Value | Description |
| --- | --- |
| **bootstrap** (default) | install/update/configure, it's the typically behavior of Ansible playbooks |
| **housekeeping** | check health and configuration, check the age of the last backup |
| **shutdown** | scale Authelia to 0 (protected applications stay locked) |
| **uninstall** | remove Authelia (Please be aware, that everything will be deleted) |

> [!NOTE]
> If your own project doesn't use `playbook_action`, than the Ansible role works as expected: It only bootstraps the options.

## Configuration
Customize the deployed software by overriding the role's variables in your inventory.

> [!IMPORTANT]
> Make sure to copy the following dictionary structure into your inventory and override at least all variables defined in `defaults/main.yaml`.

```yaml
---
# Example: <ansible-tole-template>-configs.yaml
dictionary:
  structure: 1
```

| Variable | Default Value | Description |
| --- | --- | --- |
| dictionary.structure | 1 | Example |

## Secrets
Please provide the following secrets as dictionary structure based on your preferred secret handling.

```yaml
---
# Example: <ansible-role-template>-secrets.yaml
###
# WARNING: This is not for production usage!
###
# In a productive inventory, encrypt this file secrets.yaml by ansible-vault first.
# Afterwards, change all secrets with your own values.
#
# Eg.
# > ansible-vault encrypt secrets.yaml
# > ansible-vault edit secrets.yaml
vault_dictionary:
  structure_token: "T0K3N-EX4MPLE-DON-T-WORK-DON-T-USE" 
```


## Requirements
This role needs following prerequisites:
* none (no dependencies & no specific environment)

## Author
Get in contact with me by visiting my Github profile, and start a PR:
Olaf Sonderegger (github.com/0x01af)
