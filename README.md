Run playbook

# ansible-playbook -i inventories/dev/hosts.ini playbooks/02-linux-update.yml
# ansible-playbook -i inventories/dev/hosts.ini playbooks/01-ping.yml
# ansible-playbook -i inventories/dev/hosts.ini playbooks/13-install-docker.yml

Verify 

# ansible all -i inventories/dev/hosts.ini -m command -a "git --version"
# ansible all -i inventories/dev/hosts.ini -m command -a "docker --version"