# qed standup in pycharm
This page documents how to run the web application server and various dependencies via Pycharm from a development machine after the qed repository has been cloned. Details on how to install pycharm are on the dev environment setup wiki.

## Create qed python project

### open git directory as a project in pycharm

### 1) set python interpreter
If you have docker installed you can use our dockerized python image this way: https://www.jetbrains.com/help/pycharm/using-docker-as-a-remote-interpreter.html

select the anaconda python 3.X in pycharm   
interpreter to see pycharm choices  
with Project:ubertool_eco selected; Files-> (Default) Settings ->Project Interpretor

to set custom requirements file
Settings _ Tools - Python Integrated Tools
set Package requirements file to wherever\requirements_qed\requirements.txt  

## Create pycharm configurations
Within the qed project, you can now create a number of configurations that simulate the services that are used on a server when deployed. These include the django front end that shows web content, the flask back end which provides model and data services, two running databases (mongo and redis) and a job queue (celery) to handle work loads as they scale.

### 2) Create a django configuration
you should already have a django run configuration icon in the upper right  

    select Edit Configurations from the dj drop-down list
    under Environment: Environment Variables add django settings file (..., then +)
    name:DJANGO_SETTINGS_MODULE
    value:settings_local

run from pycharm by clicking the green arrow in the title bar nest  
to the qed_*** icon  
or you may have to configure by selecting Edit Configurations in the title bar  
and associating python with manage.py

pycharm alternative- run django manually from the command line

     python manage.py
     # you can then visit your browser in (for example):  
     # <http://127.0.0.1:5000/>

### 3) Create a flask configuration
to run flask back end create a second pycharm configuration as a python script
and point it to qed/ubertool_ecorest/flask_cgi.py

### 4) Create a mongo configuration
* [intellij mongo plugin installation](https://www.youtube.com/watch?v=2Cd8rznMOho)
* needs write access to c:/data/db # right click directory, Properties, Security, Full Control
* run mongod from install directory c:\\Program Files\MongoDB\Server\3.4\bin\mongod # or wherever

### 5) Create a redis configuration

     #run redis from the src subdirectory from where it was unzipped after compilation:
     redis-server #mac/linux 
     redis-server.exe redis.windows-service.conf 
 
* on my mac I had to pip install rather than conda install redis
* pip install recommended on [pypi](https://pypi.python.org/pypi/redis)
   
### 6) Create a celery configuration

    cd ...ubertool_ecorest
    # using the anaconda prompt instead of pycharm
    celery -A celery_qed.tasks worker -Q sam -c 1 --loglevel=DEBUG -n sam_worker

* celery should already be installed in python/conda
* but needs to be downgraded for windows
* for windows install celery 3.1.4 since current version (as of 4.1.0) does not support windows

## Miscellaneous pycharm settings

[LF and CRLF line endings](https://www.jetbrains.com/help/pycharm/2017.1/handling-lf-and-crlf-line-endings.html)

    #linux command line
    git config --global core.autocrlf input
    #windows command line
    git config --global core.autocrlf true

[Managing PyCharm Plugins](https://plugins.jetbrains.com/pycharm)

    #File -> Settings -> Plugins
