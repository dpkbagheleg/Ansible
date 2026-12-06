Run playbook
Comand 

```Bash
copy First time key
# ansible-playbook -i inventories/dev/hosts.ini playbooks/00-copy_ssh_keys.yml -k
# ansible-playbook -i inventories/dev/hosts.ini playbooks/02-linux-update.yml
# ansible-playbook -i inventories/dev/hosts.ini playbooks/01-ping.yml
# ansible-playbook -i inventories/dev/hosts.ini playbooks/10-docker-install.yml

Verify 

# ansible all -i inventories/dev/hosts.ini -m command -a "git --version"
# ansible all -i inventories/dev/hosts.ini -m command -a "docker --version"
# ansible all -i inventories/dev/hosts.ini -m command -a "shutdown now"


```