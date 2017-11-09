## Pycharm configuration 

### open git directory as a project in pycharm

### set python interpreter
select python 2.7 or 3.X in pycharm (cygwin python interpreters not supported)  
setup requires pip and some_env? which are preinstalled with python 2.7+  
interpreter to see pycharm choices  
with Project:ubertool_eco selected; Files-> (Default) Settings ->Project Interpretor  

### django configuration
you should already have a django run configuration icon in the upper right  
select Edit Configurations from the dj drop-down list
under Environment: Environment Variables add django settings file (..., then +)
name:DJANGO_SETTINGS_MODULE, value:settings_local

run from pycharm by clicking the green arrow in the title bar nest  
to the qed_*** icon  
or you may have to configure by selecting Edit Configurations in the title bar  
and associating python with manage.py

to run flask back end create a second pycharm configuration as a python script
and point it to qed_ubertool/ubertool_ecorest/flask_cgi.py

### pycharm settings

[LF and CRLF line endings](https://www.jetbrains.com/help/pycharm/2017.1/handling-lf-and-crlf-line-endings.html)

    #linux command line
    git config --global core.autocrlf input
    #windows command line
    git config --global core.autocrlf true

[Managing PyCharm Plugins](https://plugins.jetbrains.com/pycharm)

    #File -> Settings -> Plugins
