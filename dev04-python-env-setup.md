# conda setup
This page is designed to give some basics on managing the python environment with conda. Installation details can be found at [anaconda](https://www.anaconda.com/download/) on the dev setup page. 
* [Anaconda documentation](https://docs.anaconda.com/anaconda/)
* [Anaconda cheat sheet](http://conda.pydata.org/docs/_downloads/conda-cheatsheet.pdf)

## Install locations
* default install location on windows @ C:\Users\lan___id\AppData\Local\Continuum\Anaconda3 (or2) (hidden on epa machines)  
* default install location on mac @ ~/anaconda/bin/python

# conda management

## general conda info and configuration
    # epa win10 should use anaconda prompt, not bash, for pycharm compatibility
    conda --version
    conda info
    conda info --envs
    conda list
    python -V
    #conda channels are controlled in the .condarc file

## managing environments and python versions
    # epa win10 should use anaconda prompt, not bash, for pycharm compatibility
    #anaconda prompt is windows prompt with stuff prepended to path
    conda info --envs
    conda update -n base conda # update conda itself
    conda update -n root conda # update conda itself on win10
    conda update python #update subversion
    conda create -n py36 python=3.6 anaconda
    activate py36
    pip install --upgrade pip # for when using the shell script

## install all qed dependencies
    # windows machines must have c++ build tools installed, macs xcode, linux dev tools:
    # http://landinghub.visualstudio.com/visual-cpp-build-tools
    # with py36 activated
    # navigate to a requirements_qed directory in qed_*, 
    # then run our bash script that conda or pip installs all our dependencies
    # linux/mac
    bash ./install_conda_packages.sh# this conda or pip installs all dependencies
    # windows from virtual env on anaconda prompt, may need to have git-scm installed
    install_conda_packages.sh 
    # check to see if gdal was installed ok
    gdalinfo --version

## create virtualenv if you do not have one (optional with anaconda)  
also can be done from pycharm  
with Project:qed_*** selected; Files-> (Default) Settings ->Project Interpretor  
click gear and then create conda env or virtualenv  
name: env; dir ~/git/qed/ubertool_eco (where you cloned the repo)  
conda python version 3.6  
this directory is already git ignored in the repo

## adding packages to python in pycharm
with Project:qed_*** selected; Files-> (Default) Settings ->Project Interpretor  
select the + at the bottom left
we need to find the right channels and set that up here

## manual addition of packages to python
if you need to run a configuration addition for conda env  
for a conda env you may have to use the command line and  
activate the virtual environment from the repo directory  

     ./env/Scripts/activate

and then

    conda install something
    # if conda does not natively find it, google to see if
    # another conda channel has it, for example:
    conda install -c conda-forge tabulate
    conda install -c conda-forge flask-restful
    # only then resort to a pip install
    pip install whatever_package_conda_didnt_install
    
## use windows power shell with conda (but anaconda prompt installed with anaconda is better)

Settings - Tools - Terminal - Application Settings Shell Path
change to:
C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe

    # change your python version for powershell
    # Browse to the PowerShell executable, right-click, run as administrator.
    # in powershell
    Set-ExecutionPolicy Unrestricted
    # restart powershell as administrator
    (Get-ItemProperty -Path 'Registry::HKEY_LOCAL_MACHINE\System\CurrentControlSet\Control\Session Manager\Environment' -Name PATH).Path
    # let powershell know which python version you want to use
    $newPath=’C:\Users\epa_lan_id\AppData\Local\Continuum\Anaconda3\python.exe’
    Set-ItemProperty -Path 'Registry::HKEY_LOCAL_MACHINE\System\CurrentControlSet\Control\Session Manager\Environment' -Name PATH –Value $newPath
