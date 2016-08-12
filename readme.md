Hadoop
These Ansible playbooks will build a Hadoop cluster of HDP, CLoudera or Biginsights flavour on REdhat6/7 and ubuntu 14+.
This playbook can be run on any existing or new hardware for deploying hadoop.


Requirements
Ansible >= 2.1.
Expects RHEL/CentOS 6/7 or Ubuntu 14 hosts.


Features
It install HDP and BigInsights using Ambari blueprints
It install cloudera using cloudera api v10
It can install HDFS and YARN HA
Memory setting is scaled up according the hardware capacity
user can dynamically select the host for services in CLoudera
configure security of cluster using custom security module


Configuration
for running playbook,you need to configure group_vars/all and hosts-ambari or hosts-cloudera according to flavour whether HDP/BigInsights or Cloudera
for more details about hosts-* and group_vars/all file see hosts.md and all_vars.md


Installation
for install HDP/BigInsights: ansible-playbook -i hosts-ambari site.yml
for install cloudera: ansible-playbook -i hosts-cloudera site.yml


Accessing Ambari/Cloudera
After installing of manager, you can see the progress of installtion of hadoop component by accessing interface.
for ambari: go to <Master-ip>:8080
for cloudera: go to <Master-ip>:7180
credentials: admin/admin