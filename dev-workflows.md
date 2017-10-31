# end of sprint deploy procedure
## check that all needed pull requests resolved 

Resolve dev/master branch status by checking the branches github pages for each of the deployed repos on the [main wiki page](https://github.com/quanted/qed/wiki).

## cloning and setting up the qed repo
    # within qed_project repo (where _project = _blank (for everything), _cts, _cyan, 
    #_hem, _hms, _hwbi, _pisces, or _uber)
    git clone https://github.com/quanted/qed_project.git # e.g project = ubertool
    cd qed_project
    git checkout branch # where branch = dev, master, etc
    git pull    
    #the first time after cloning repo or whenever a new submod is added
    git submodule foreach --recursive git status # make sure nothing detached, etc
    git submodule update --init --recursive

## local recursive updating of qed
    #everytime
    git submodule foreach --recursive git checkout dev # or some other branch
    #or, if you do not have the branch locally
    #git submodule foreach --recursive git checkout dev origin/dev # or some other branch
    git submodule foreach --recursive git fetch
    git submodule foreach --recursive git pull origin dev # or some other branch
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

## pull requests for all dev-master different branches

Merge approvals by a qed admin different from whomever initiated the pull request.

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

## if problems

    # removing git submodules
    git submodule deinit <asubmodule> #no slashes
    git rm <asubmodule>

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

## checking docker configuration

    #log docker-compose initiation
    sudo docker-compose up > docker-compose.log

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
    sudo docker exec -it qed_cts_nodejs_1 /bin/bash
    sudo docker exec -it qed_ecorest_1 /bin/bash
    sudo docker exec -it qed_qed_nginx_1 /bin/bash
    # you can only run what docker has installed
    exit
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

## check security

* get security grades
* run gixy for nginx configuration
   
   
## Celery Environment Setup (SAM example):   
   
#### Celery Setup: (recommend installing in python env)   
 * [install celery](http://docs.celeryproject.org/en/latest/getting-started/introduction.html)   
	* if using redis as broker: [download redis 2.4.6](https://github.com/rgl/redis/downloads)   
 * WINDOWS: install celery 3.1.4 (Current version 4.1.0 does not support windows)   
	* use updated windows [requirements.txt](https://docs.google.com/document/d/1FRtBtGwng4xgTNudT0OMNyLbRhMuy9V0DRT0a-TWgpg/edit?usp=sharing)   
   
#### Redis Server:   
 * Install redis for the appropriate operating system.   
 * Execute redis-server.exe   
    
 #### PyCharm Setup:   
 * Create new 'Run/Debug Configuration' using 'Python'   
 * Set script to 'C:\PATHTO celery.exe in env'   
	* example: 'C:\Program Files\Anaconda3\env\py36_qed\Scripts\Celery.exe'   
 * Set Script parameters to: '-A tasks worker -Q sam -loglevel=debug -concurrency=1 -n sam_worker'   
 * Set Working Directory to 'C:\PATHTO celery.exe in env'   
	* example: 'C:\Program Files\Anaconda3\env\py36_qed\Scripts\Celery   
 * Save/Apply and Run celery (trying to run in debug mode fails)

### Additional Info:
* sample code can be found in quanted\qed_ubertool sam branch
* In pycharm with run flask_cgi.py and django in debug mode, celery can be run and watched
* [QED celery process diagram](https://docs.google.com/presentation/d/1qER3yLs58ja8SIv9sLCPR_AYyw7pCqjrUmFMEn1UEPg/edit?usp=sharing)   
 



