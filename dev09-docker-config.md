`subscription-manager repos --list`  
`subscription-manager repos --enable rhel-7-server-extras-rpms`  
`yum install git`  
`yum install httpd`  
`systemctl start httpd`  
`systemctl enable httpd`  
`yum install docker`  
`systemctl start docker`  
`systemctl enable docker`   
`systemctl stop docker`  
`mv /var/lib/docker /data/docker`  
`ln -s /data/docker /var/lib/docker`  
`systemctl start docker` 