# Hadoop
These Ansible playbooks will build a Hadoop cluster of HDP, Cloudera or BigInsights flavour on Redhat6/7 and Ubuntu 14+.
This playbook can be run on any existing or new hardware for deploying hadoop.


# Requirements
* Ansible >= 2.1.
* Expects RHEL/CentOS 6/7 or Ubuntu 14 hosts.


# Features
* It install HDP and BigInsights using Ambari blueprints
* It install Cloudera using cloudera API v10
* It can install HDFS and YARN HA
* Password are encrypted using ansible-vault in group_vars/passwords.yml
* Memory setting is scaled up according the hardware capacity
* User can dynamically select the host for services in Cloudera
* Configure security of cluster using custom security module in library folder

# Configuration
* For running playbook,you need to configure hosts, group_vars/all, and group_vars/passwords.yml files only.
* For more details about hosts and group_vars files see [hosts.md](https://github.com/prakulS/project/wiki/hosts.md) and [all_vars.md](https://github.com/prakulS/project/wiki/all_vars.md)


# Installation
* For install Hadoop: **ansible-playbook -i hosts site.yml -u `<USER>` -k --ask-vault-pass**  
Password for vault is: **vault**

# Accessing Ambari/Cloudera
After installation of manager, you can see the progress of installation of hadoop component by accessing its interface.
* for Ambari GUI: go to `<Master-ip>`:8080
* for Cloudera GUI: go to `<Master-ip>`:7180  
**credentials: admin/admin**