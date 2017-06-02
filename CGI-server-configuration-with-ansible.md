# Ansible
We manage CGI servers through the use of ansible, we have a private repository that contains our [ansible configuration scripts](https://github.com/puruckertom/qed_ansible). These scripts are deployed on server 7 and can also be used from a machine with the appropriate firewall rules exemptions.

## Ansible server setup 
We are using 7 as an ansible server within cgi. There is a shell script [cgi_server_setup.sh](https://github.com/puruckertom/qed_ansible/blob/master/cgi_server_setup.sh) that registers with red hat, updates yum, installs epel and installs ansible so that the ansible tools are available. This repo is currently kept in ~/git/qed_anisible directory.

You can also pip install ansible locally.

## Hosts file
[ansible hosts](http://docs.ansible.com/ansible/intro_inventory.html)
/etc/ansible/hosts
Must add the “hosts” you want to control with Ansible, e.g.

    [cgi1]
    172.20.100.11
    [cgi3]
    172.20.100.13
    [do]
    138.197.45.209

etc..
Only machines added to the Ansible hosts file can be controlled with Ansible

## testing connection

    ansible all -m ping # only if keys set up
    ansible cgi3 -k -u cgifadmin -m ping
    #-u => username to SSH into server with (cgifadmin)
    #-k => prompt for user’s login password (since we do not currently use SSH keys)

## executing playbooks
[private config doc](https://docs.google.com/spreadsheets/d/1S8RlKD-18UcGL2VLuVytPhsthyA5fFHLuua_nVpw00g/edit#gid=0)

    ansible-playbook -k -K qed-pull-code.yml --extra-vars="host=cgi1"    
    ansible-playbook -k -K qed-pull-code.yml --extra-vars="host=cgi3"
    Enter in SSH password for server 1
    enter in sudo password = blank
    enter in git credentials for private repos






