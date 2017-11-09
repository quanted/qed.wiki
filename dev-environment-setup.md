# Creating a qed local development environment

## github 

### get a github account if you do not have one 
* create a github account if you do not have one
* get yourself added to the quanted group

### Install github for desktop

* [github for desktop](https://help.github.com/desktop/guides/getting-started/installing-github-desktop/)
* [install xcode (macs)](https://developer.apple.com/xcode/)

### Install git for command line
* windows command line git commands install git-scm  
* [git-scm](https://git-scm.com/downloads/)

### Caching git hub credentials on windows

    git config --global credential.helper wincred

## Install python
os and 32 and 64-bit dependent installation files
install python 2.7.x and/or 3.X via anaconda at https://www.continuum.io/downloads  
default location on windows @ C:\Users\lan___id\AppData\Local\Continuum\Anaconda3 (or2) (hidden on epa machines)  
default location on mac @ ~/anaconda/bin/python

### Set windows path (for Windows)
Select Start, select Control Panel. double click System, and select the Advanced tab.
Click Environment Variables. ...
In the Edit System Variable (or New System Variable) window, specify the value of the PATH environment variable for pythonpath to C:\Users\lan___id\AppData\Local\Continuum\Anaconda3

### Install cygwin (optional for Windows 7)

[cygwin installation](https://cygwin.com/faq.html#faq.setup.setup)

## Install pycharm

## Clone qed project from git
clone from git from parent of where you want to have source  
you may want to use your elevated privileges to create a git directory on  
the root drive of your machine, for example c:\git

    git clone https://github.com/quanted/qed.git
    git checkout current_dev_branch

## Create virtual environment (optional)
create virtualenv if you do not have one (optional with anaconda)  
also can be done from pycharm  
with Project:qed_*** selected; Files-> (Default) Settings ->Project Interpretor  
click gear and then create conda env or virtualenv  
name: env; dir ~/git/qed/ubetool_eco (where you cloned the repo)  
python version 2.7  
this directory is already git ignored in the repo

if you need to run a configuration addition for conda env  
for a conda env you may have to use the command line and  
activate the virtual environment from the repo directory  

     ./env/Scripts/activate

and then

    pip install whatever_package_conda_didnt_install
    or conda install 



### manual configuration
to run manually from the command line (not necessary in pycharm)

     python manage.py

you can then visit your browser in (for example):  
<http://127.0.0.1:5000/>

## bash configuration

### modify .bashrc in home directory
* [bashrc generator](http://bashrcgenerator.com/)

### modify prompt 

    export PS1="\A \w \\$ \[$(tput sgr0)\]"

## install databases

### install mongodb

* [mongodb](https://docs.mongodb.com/manual/administration/install-community/)

### install mongo pycharm plugin

* [intellij mongo plugin installation](https://www.youtube.com/watch?v=2Cd8rznMOho)

### run mongo

* needs write access to c:/data/db # right click directory, Properties, Security, Full Control
* run mongod from install directory c:\\Program Files\MongoDB\Server\3.4\bin\mongod # or wherever

### celery and redis setup   
   
#### celery is pip or conda installed via requirements.txt  
 * WINDOWS: install celery 3.1.4 (Current version 4.1.0 does not support windows)  

#### using redis as broker: 
 * windows: [download redis](https://github.com/rgl/redis/downloads)   
 * linux/mac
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
___
# Other useful installs

## platform-independent
* gdal
* google earth engine
* [install r](http://archive.linux.duke.edu/cran/)
* [install rstudio](https://www.rstudio.com/products/rstudio/download/#download)
* jetbrains webstorm
* sublime text
* db browser for sqlite
* postman
* google app engine
* dropbox
* kindle
* microsoft office
* docker
* google drive
* gitter
* slack
* chrome
* skype
* spotify
* anaconda navigator

## mac extras
* antisleep (app store)
* memory clean (app store)
* avast mac security
* [omnidisksweeper](https://www.omnigroup.com/more)
* [xquartz - tcl/tck for R](https://www.xquartz.org/)

### mac finder setup
* finder -> preferences -> show all filename extensions
* finder -> configure favorites (macintosh hd, desktop, applications, downloads, user, dropbox, git)
* finder -> view -> show path bar
* [show hidden files](http://ianlunn.co.uk/articles/quickly-showhide-hidden-files-mac-os-x-mavericks/)

### iterm2 setup
* [iterm2 for mac](https://www.iterm2.com/)
* [git clone https://github.com/mbadolato/iTerm2-Color-Schemes.git](http://iterm2colorschemes.com/)
* create new: preferences -> profile -> ubuntu
* linked to iterm2 color scheme
* preferences -> general -> native full screen
* preferences -> appearance -> show tab even when there is only one
* preferences -> profiles -> general -> working directory and send text at start ls -al

## windows extras

### cygwin configuration (probably will be killed by windows 10)
* [minnty](https://github.com/mintty/mintty/wiki/Tips)
* [minnty color scheme](http://www.rosipov.com/blog/mintty-color-scheme-cygwin/)
* [solarized colors](https://github.com/seebi/dircolors-solarized)
* [dircolors](http://randomartifacts.blogspot.com/2012/10/a-proper-cygwin-environment.html)
