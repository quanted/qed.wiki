# end of sprint deploy procedure
## all needed pull requests resolved - dev/master branch status
* [ubertool_app](https://github.com/quanted/ubertool_app/branches)
* [ubertool_app](https://github.com/quanted/ubertool_app/branches)
* [ubertool_app](https://github.com/quanted/ubertool_app/branches)
* [ubertool_app](https://github.com/quanted/ubertool_app/branches)
* [ubertool_app](https://github.com/quanted/ubertool_app/branches)
* [ubertool_app](https://github.com/quanted/ubertool_app/branches)
* [ubertool_app](https://github.com/quanted/ubertool_app/branches)
* [ubertool_app](https://github.com/quanted/ubertool_app/branches)
* [ubertool_app](https://github.com/quanted/ubertool_app/branches)
* [ubertool_app](https://github.com/quanted/ubertool_app/branches)
* [ubertool_app](https://github.com/quanted/ubertool_app/branches)

## local testing of dev branch changes across submodules
within qed_project repo (project = cts, cyan, hem, hms, hwbi, pisces, pop, sam, uber)

    git checkout dev
    git pull    
    #the first time after cloning repo or whenever a new submod is added
    git submodule update --init --recursive
    #everytime
    git submodule foreach --recursive git checkout dev
    git submodule foreach --recursive git fetch
    git submodule foreach --recursive git pull origin dev
    git submodule foreach --recursive git status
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
    git submodule update --init --recursive
    #everytime
    git submodule foreach --recursive git checkout master
    git submodule foreach --recursive git fetch
    git submodule foreach --recursive git pull origin master
    git submodule foreach --recursive git status
    sudo docker-compose down
    sudo docker-compose up -d
    nosetests
    <https://qedinternal.epa.gov>

## check the docker log to see what is going on

    sudo docker-compose logs