# Hadoop Deployment Automation by Persistent (HDAP)
These Ansible playbooks will help to deploy hadoop cluster for Hortonworks, Cloudera and BigInsights on any number of nodes. While doing this, one don’t need to worry about the OS (as long as it is: Ubuntu, CentOS 6, CentOS 7, RedHat 6, RedHat 7) and its prerequisites. 

# Requirements
* Ansible >= 2.1.
* Expects RHEL/CentOS 6/7 or Ubuntu 14 hosts.

# Features
* Just need to define Hadoop distribution as a variable. User doesn’t need to know specifics of Cloudera, Hortonworks or BigInsights deployment information. 
* It installs HDP and BigInsights using Ambari blueprints
* It installs Cloudera using cloudera API v10
* It can install HDFS and YARN HA
* Password are encrypted using ansible-vault in group_vars/passwords.yml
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

# License  

# Author Information  
