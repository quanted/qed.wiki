# end of sprint deploy procedure
## check that all needed pull requests resolved - resolve dev/master branch status
* [qed](https://github.com/quanted/qed/branches)
* [templates_qed](https://github.com/quanted/templates_qed/branches)
* [static_qed](https://github.com/quanted/static_qed/branches)
* [splash_app](https://github.com/quanted/splash_app/branches)
* [cts_app](https://github.com/quanted/cts_app/branches)
* [cyan_app](https://github.com/quanted/cyan_app/branches)
* [hem_app](https://github.com/quanted/hem_app/branches)
* [hms_app](https://github.com/quanted/hms_app/branches)
* [hwbi_app](https://github.com/quanted/hwbi_app/branches)
* [pisces_app](https://github.com/quanted/pisces_app/branches)
* [sam](https://github.com/quanted/sam/branches)
* [ubertool_app](https://github.com/quanted/ubertool_app/branches)
* [ubertool_ecorest](https://github.com/quanted/ubertool_ecorest/branches)
* [ubertool](https://github.com/quanted/ubertool/branches)
* [wqt_app](https://github.com/quanted/wqt_app/branches)


## recursive updating of entire django project

    # within qed_project repo (where _project = _blank (for everything), _cts, _cyan, 
    #_hem, _hms, _hwbi, _pisces, or _uber)
    git clone https://github.com/quanted/qed_project.git # e.g project = ubertool
    cd qed_project
    git checkout branch # where branch = dev, master, etc
    git pull    
    #the first time after cloning repo or whenever a new submod is added
    git submodule foreach --recursive git status # make sure nothing detached, etc
    git submodule update --init --recursive
    #everytime
    git submodule foreach --recursive git checkout branch
    #or, if you do not have the branch locally
    #git submodule foreach --recursive git checkout branch origin/branch
    git submodule foreach --recursive git fetch
    git submodule foreach --recursive git pull origin branch
    git submodule foreach --recursive git status

## local testing of dev branch changes across submodules

    #any necessary changes to the qed_project repo need to be manually moved to branch of qed repo
    #pycharm Code- Optimize Imports while viewing requirements.txt
    #pycharm Code - Inspect Code - Whole Project
    #pycharm Code - Code Cleanup
    #pycharm testing- using settings_local.py
    #pycharm - stand up flask in configurations
    #pycharm- run django via configurations
    nosetests

## requirements.txt updates, etc. as needed for qed host project and docker python build

## pull requests for all dev-master different branches

## merge approvals by a qed admin

## local testing of master branches
within qed project

    git checkout master
    git pull    
    #the first time after cloning repo or whenever a new submod is added
    git submodule update --init --recursive
    #everytime
    git submodule foreach --recursive git checkout master
    git submodule foreach --recursive git fetch
    git submodule foreach --recursive git pull origin master
    git submodule foreach --recursive git status
    #pycharm Code- Optimize Imports while viewing requirements.txt
    #pycharm Code -Inspect Code - Whole Project
    #pycharm testing
    #any fixes need to be pushed to dev or other branch and then reintegrated
    #pycharm - stand up flask in configurations
    #pycharm- run django via configurations
    nosetests

## cgi deploy from /var/www/qed

    cd /var/www/qed
    git checkout master
    git pull    
    #the first time after cloning repo or whenever a new submod is added
    git submodule foreach --recursive git status
    git submodule update --init --recursive
    #everytime
    git submodule foreach --recursive git checkout master
    git submodule foreach --recursive git fetch
    git submodule foreach --recursive git pull origin master
    git submodule foreach --recursive git status
    sudo docker-compose down
    sudo docker-compose up -d
    #or to rebuild
    sudo docker-compose up --build -d
    nosetests
    <https://qedinternal.epa.gov>

## checking docker configuration

    #we just want to restart front end django
    sudo docker ps -a #list containers
    sudo docker restart qed_qed_django_1 #(or whatever container)
    #manage images
    sudo docker images
    sudo docker rmi qed_somename #qed_py27, qed_ecorest
    
    #then rebuild to force new image
    #to remove all the containers at once
    sudo docker rm -f $(sudo docker ps -qa)

    #to rebuild
    sudo docker-compose up --build -d
    --build to build/rebuild
    -d to run in detached mode

    #check to see if everything is ok
    sudo docker-compose ps
    sudo docker exec -it qed_qed_django_1 /bin/bash
    python manage.py runserver #look for errors

    ## check the docker log to see what is going on
    sudo docker-compose logs

    ## check disk space

    $ df -h #disk free in human readable format
    [cleanup](https://www.digitalocean.com/community/tutorials/how-to-remove-docker-images-containers-and-volumes)

    #List images
    sudo docker images -a
    #remove specific images
    sudo docker rmi Image Image

    #list dangling images
    sudo docker images -f dangling=true
    #remove dangling images
    sudo docker rmi $(sudo docker images -f dangling=true -q)

## git stuff

### removing git submodules

    git submodule deinit <asubmodule> #no slashes
    git rm <asubmodule>
