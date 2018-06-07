# cgi access

[provisioning virtual machines on cgi](https://docs.google.com/document/d/1qBAX_GVbmmMFwDOTTkOC3Z2wCIy11UP99qTTkxprRpo/edit#heading=h.e5czurd4vlmh)

[original cgi access](https://docs.google.com/document/d/1F_1sv75rukeB4CEx_a6Jmrq2nZoKA48iVFCtZhO5QUU/edit)

email or call cloud service desk.

1-877-505-2736 – option1
Cloud.ServiceDesk.INFRA@cgi.com

## yum on red hat

[yum cheat sheet](https://access.redhat.com/sites/default/files/attachments/rh_yum_cheatsheet_1214_jcs_print-1.pdf)

## installing R and shinyR

    sudo cat yum.log
    yum list installed
    sudo yum install -y epel-release
    sudo yum update -y 
    sudo yum install -y R

# Ansible configuration of servers
We manage CGI servers through the use of ansible, we have a private repository that contains our [ansible configuration scripts](https://github.com/puruckertom/qed_ansible). These scripts are deployed on server 7 and can also be used from a machine with the appropriate firewall rules exemptions if ansible is yum/pip installed locally.

## Ansible server setup 
We are using 7 as an ansible server within cgi. There is a shell script [cgi_server_setup.sh](https://github.com/puruckertom/qed_ansible/blob/master/cgi_server_setup.sh) that registers with red hat, updates yum, installs epel and installs ansible so that the ansible tools are available. This repo is currently kept in ~/git/qed_anisible directory.

    #confirm installation
    cat /etc/redhat-release
    ansible --version

## Hosts file
Ansible uses a [hosts](http://docs.ansible.com/ansible/intro_inventory.html) file that creates named keys for controlling hosts. Ours is located [here](https://github.com/puruckertom/qed_ansible/blob/master/hosts). On servers it may be located in /etc/ansible/hosts.

    [cgi1]
    172.20.100.11
    [cgi3]
    172.20.100.13
    etc..

Only machines added to the Ansible hosts file can be controlled with Ansible

## Testing connectivity
We can test the ansible hosts by pinging them with the following commands. We do not have keys set up on cgi yet so this needs to be done one at a time.

    ansible all -m ping # only if keys set up
    ansible cgi3 -k -u cgifadmin -m ping
    #-u => username to SSH into server with (cgifadmin)
    #-k => prompt for user’s login password (since we do not currently use SSH keys)

## Executing QED Environment Configuration playbook
[private config doc](https://docs.google.com/spreadsheets/d/1S8RlKD-18UcGL2VLuVytPhsthyA5fFHLuua_nVpw00g/edit#gid=0)

    ansible-playbook -k -K qed-cgi-environ.yml --extra-vars="host=cgiX"

## Executing QED Django Server Pull Code playbook
    ansible-playbook -k -K qed-pull-code.yml --extra-vars="host=cgiX"    
    Enter in SSH password for server 1
    enter in sudo password = blank
    enter in git credentials for private repos

# security resources

* [ssldecoder](https://ssldecoder.org/) - enter qed.epa.gov
* [strong ssl security on nginx](https://raymii.org/s/tutorials/Strong_SSL_Security_On_nginx.html)
* [mozilla on server side TLS](https://wiki.mozilla.org/Security/Server_Side_TLS)
* [getting a security grade - enter qed.epa.gov](https://www.ssllabs.com/ssltest/ )
* [nginx tls 1.3](https://ma.ttias.be/enable-tls-1-3-nginx/)
* [gixy](https://github.com/yandex/gixy)



