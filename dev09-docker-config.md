## installing docker
    subscription-manager repos --list
    subscription-manager repos --enable rhel-7-server-extras-rpms
    yum install git
    yum install httpd
    systemctl start httpd
    systemctl enable httpd
    yum install docker
    systemctl start docker
    systemctl enable docker
    systemctl stop docker
    mv /var/lib/docker /data/docker
    ln -s /data/docker /var/lib/docker
    systemctl start docker

## upgrading docker
    # stop the docker service
    $ sudo service docker stop

    # download the latest docker binary and replace the current outdated docker
    # DEPRECATED WAY TO UPGRADE DOCKER: $ sudo wget https://get.docker.com/builds/Linux/x86_64/docker-latest -O /usr/bin/docker
    $ sudo yum update docker-engine

    # start the docker service
    $ sudo service docker start

    # check the version
    $ sudo docker version