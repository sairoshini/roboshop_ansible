Ansible_conf file cahge chese types 4 types
1.ENV_VARIBLE
2.current working dir lo yemyn ansible conf file vundha ------> most preferable way manam diff playbooks rastham kabtii current directory lo ne ansible conf vunchukovatam best
3. home direc with .ansible.cfg
4. ledhu ante default ga /etc/ansible/ansible.cfg



ila priority wise ansible conf file ni check chesukuntundhi

ansible --version isthe akada neku e info antha vuntundhi
============================================================
ansible [core 2.14.18]
  config file = /etc/ansible/ansible.cfg
  configured module search path = ['/root/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']
  ansible python module location = /usr/lib/python3.9/site-packages/ansible
  ansible collection location = /root/.ansible/collections:/usr/share/ansible/collections
  executable location = /usr/bin/ansible
  python version = 3.9.25 (main, Nov 10 2025, 00:00:00) [GCC 11.5.0 20240719 (Red Hat 11.5.0-11)] (/usr/bin/python3)
  jinja version = 3.1.2
  libyaml = True
==========================================
config file = /etc/ansible/ansible.cfg      -------- default ga ikada load aythudnhi
manam vere place lo pettochu ipudu yela annadhi chudam 
1. env variable lo path anedhi set chedam
===============================================
cat /etc/ansible/ansible.cfg isthe indulo yem ledhu so akada chepthundhi
 Since Ansible 2.12 (core):
# To generate an example config file (a "disabled" one with all default settings, commented out):
#               $ ansible-config init --disabled > ansible.cfg
ansible-config init --disabled > ansible.cfg ---------> e command isthe default settings tho ansible.cfg lo oka file load aythundhi

2. e file ni [ansible.cfg] ni oka test folder lo pettali
3. mkdir ansible-test
4. cp ansible.cfg ansible-test/ -------> ansible file ni ansible-test folder lo pettam
5. pwd lo ------> mana path check chey
6. tarawtha export ANSIBLE_CONFIG=/root/roboshop_ansible/ansible-test/ansible.cfg
7. NOW check ansible --version
8. then : ansible [core 2.14.18]
  config file = /root/roboshop_ansible/ansible-test/ansible.cfg
  configured module search path = ['/root/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']
  ansible python module location = /usr/lib/python3.9/site-packages/ansible
  ansible collection location = /root/.ansible/collections:/usr/share/ansible/collections
  executable location = /usr/bin/ansible
  python version = 3.9.25 (main, Nov 10 2025, 00:00:00) [GCC 11.5.0 20240719 (Red Hat 11.5.0-11)] (/usr/bin/python3)
  jinja version = 3.1.2
  libyaml = True

9. conf file path got changed

yemyna config cheyali ante??
================================
a file lo ki velli cheyali

line by line ravali ante setting config file lo
stdout_callback = yaml ila ivali 

inventory file kosam cheyali ante inventory file dagagara vuntundhi ala chestham.



