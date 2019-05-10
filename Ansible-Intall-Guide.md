# Component installation
This guide will go through the basic installation components with the use of Ansible roles. Ansible is a Python-based engine that automates configuration and installation of applications on your infrastructure. The quickstart repo contains Ansible roles that configures all the sub-components to get Reternal running.

## Pre-Requirements
  - Python (3.6+) + PIP
  - Ansible

## 0. Ansible configuration files
Ansible works with the principles of roles that define what, when how applications should be deployed and inventories that define your infrastructure and host-based settings. The quickstart repo contains the following directory structure:

```
inventories/
  development/
    hosts.ini (ini file that contains the host names and group definitions)
    host_vars/
      <hostname|rtn-dev-01>.yml (hosts file containing host-specific variables such as IP etc)
    group_vars/
      <group|all>.yml (variables that apply to all hosts)
      <group|reternal>.yml (variables that apply to hosts in the reternal group)
```


## Getting started
- **Clone the quickstart repo to your system:** `git clone https://github.com/d3vzer0/reternal-quickstart --recurse`
- **Navigate to the reternal-quickstart directory:** `cd reternal-quickstart`
- **Install pip dependencies:** `pip3 install -r requirements.txt`

## 0. Initial configuration
Ansible is a

## 1. Ansible Vault
The Ansible vault is an encrypted file that stores your secrets for the Reternal infrastructure. A role is included to create a template for your Vault and generate random passwords for MongoDB, JWT tokens and Reternal secrets. Execute the `ansible-playbook secrets.yml` command inside the reternal-quickstart/ansible directory to initialise the Vault.

## 2. Reternal Role
The reternal.yml file is a role definition file that states what components should be configured/installed on your infrastructure. The roles read the

### Individual options
- **Create user:** `python3 manage.py -a create -t user`
- **Import Mitre DB:** `python3 manage.py -a import -t mitre`
- **Import Techniques:** `python3 manage.py -a import -t mapping`
- **Create Default commands:** `python3 manage.py -a create -t command`