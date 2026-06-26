# Ansible Role: OpenCloud

## Table of Contents

- [Description](#description)
- [Requirements](#requirements)
- [Variables](#variables)
- [Playbook example](#playbook-example)
- [How to contribute](#how-to-contribute)

## Description

Ansible role to deploy **OpenCloud** as docker container to have a self-hosted back-up storage solution.

## Requirements

* Docker (must be installed on the target hosts)

## Installation

```bash
ansible-galaxy install cornelcristea.opencloud
```

## Variables

The role uses the following variables:

| Name | Description | Default |
|---------|-------------|---------|
| `opencloud_admin_password` | Password for 'admin' user | `admin` |
| `opencloud_data_volume` | Directory to store data on host machine | `/opt/opencloud/data` |
| `opencloud_host` | Host used to generate URL | `localhost` |
| `opencloud_log_level` | Log level | `info` |

## Playbook example

```yaml
- name: Deploy OpenCLoud
  hosts: servers
  gather_facts: true
  vars:
    opencloud_data_volume: "/mnt/opencloud"
    opencloud_host: "opencloud.domain.local"
  roles:
    - cornelcristea.nextcloud
```

## How to contribute

We welcome contributions! Here’s how you can help improve this role:

1. **Fork the repository**    
  Click the `Fork` button at the top of the repository.

2. **Clone your fork locally**

  ```bash
  git clone https://github.com/cornelcristea/ansible-role-opencloud.git
  cd ansible-role-opencloud
  ```

3. **Create a new branch**

  ```bash
  git checkout -b my-feature-branch
  ```

  * Make your changes following Ansible best practices.
  * Add or update tests if applicable.
  * Update the README for any new variables or features.
  * Test your changes:
```bash
ansible-playbook -i test/inventory test/test.yml 
```
 * Run molecule test:
```bash
molecule test
```

4. **Commit and push your changes**

  ```bash
  git add .
  git commit -m "Add feature XYZ"
  git push origin my-feature-branch
  ```

5. **Open a Pull Request (PR)**   
Submit a PR from your branch. Include a clear description of your changes and why they’re needed.

**We appreciate your contributions!**
