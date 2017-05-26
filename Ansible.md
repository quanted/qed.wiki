We can manage servers 1 and 3 by using ansible that is currently deployed on server 7.

##Hosts file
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




